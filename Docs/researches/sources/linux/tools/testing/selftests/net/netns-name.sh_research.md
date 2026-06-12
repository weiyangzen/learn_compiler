# Research: sources/linux/tools/testing/selftests/net/netns-name.sh

## Purpose
This shell selftest validates network namespace device move semantics, name conflicts, alternative interface names, and ifindex reuse across namespaces. It includes netdevsim coverage because that driver has notifier assertions useful for namespace moves.

## Important APIs/Data Structures
The script uses namespaces `NS` and `test_ns`, dummy devices `dummy-dev0`/`dummy-dev1`, alternative name `some-alt-name`, and netdevsim address `2025`. Helpers from `lib.sh` include `setup_ns`, `create_netdevsim`, `cleanup_netdevsim`, and `cleanup_ns`.

## Control Flow
It first moves a netdevsim device between namespaces and verifies it is visible in the destination. It then tests failed move on name conflict, successful move with rename, failed move with duplicate alt-name, successful alt-name transfer, and creation of same name/ifindex in separate namespaces. `fail()` records errors in `RET_CODE` without stopping immediately.

## Dependencies
It requires `ip`, `lib.sh`, netdevsim support, dummy device support, namespace support, and privilege to create/move links and assign alternative names.

## Integration Points
The test exercises rtnetlink namespace move paths and name/alt-name validation in the networking core. Netdevsim gives extra kernel-side notifier coverage compared with dummy devices alone.

## Risks
Systems without netdevsim configured will fail setup unless `lib.sh` handles it. Name and alt-name behavior depends on relatively recent iproute2 support.

## Test/Build Signals
The script prints its basename followed by `[  OK  ]` or `[ FAIL ]`. Exit status is `RET_CODE`, with detailed `ERROR:` messages for each failed step.
