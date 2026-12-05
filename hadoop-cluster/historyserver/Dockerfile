FROM vengleab/big-data-hadoop-hive-learning-cluster:base

HEALTHCHECK CMD curl -f http://localhost:8188/ || exit 1

# Hadoop bundles fusesource leveldbjni-all-1.8, which only has x86 natives (fails on arm64/Apple Silicon).
# The openlabtesting build is a drop-in replacement (same packages) that also ships linux64/aarch64.
RUN curl -fsSL -o /opt/hadoop/share/hadoop/hdfs/lib/leveldbjni-all-1.8.jar \
    https://repo1.maven.org/maven2/org/openlabtesting/leveldbjni/leveldbjni-all/1.8/leveldbjni-all-1.8.jar

ENV YARN_CONF_yarn_timeline___service_leveldb___timeline___store_path=/hadoop/yarn/timeline
RUN mkdir -p /hadoop/yarn/timeline
VOLUME /hadoop/yarn/timeline

ADD run.sh /run.sh
RUN chmod a+x /run.sh

EXPOSE 8188

CMD ["/run.sh"]
