# springboot-kafka

Spring Boot에서 Kafka로 메시지를 보내고 받는 예제입니다.
폴더마다 독립된 Gradle 프로젝트입니다.

| 폴더 | 내용 |
|---|---|
| [springboot-kafka-producer](springboot-kafka-producer) | Spring Kafka의 KafkaTemplate으로 메시지 발행 |
| [springboot-kafka-consumer](springboot-kafka-consumer) | Spring Kafka의 @KafkaListener로 메시지 수신 |
| [springboot-apache-kafka](springboot-apache-kafka) | Spring Kafka 없이 kafka-clients의 Producer로 직접 발행 |

환경: Spring Boot 2.7 · JDK 11

## 실행

브로커 3대로 구성한 Kafka를 Docker Compose로 띄웁니다.

```bash
docker compose -f springboot-kafka-producer/src/main/resources/docker.compose/docker-compose.yml up -d
```

토픽 `topic-sample`을 만든 뒤, consumer를 실행하고 producer의 테스트로 메시지를 보냅니다. 토픽 생성 명령은 docker-compose.yml 아래쪽 주석에 있습니다.

```bash
./gradlew bootRun
```

```bash
./gradlew test
```
