# Research: sources/linux/tools/testing/selftests/net/rds/README.txt

## Purpose

The README documents the RDS-TCP selftests, their goal, usage, options, and expected coverage output. It explains that the tests create two namespaces, pass hash payloads over RDS sockets, and optionally generate RDS gcov reports.

## Important APIs/Data Structures

- The documented runner is `run.sh`.
- Options include `-d` for log directory, `-l` for packet loss, `-c` for packet corruption, and `-u` for packet duplication.
- `config.sh` prepares kernel `.config` files, optionally with `-g` for gcov.
- The workload is described as 50,000 64-character hashes over RDS.

## Control Flow

The README recommends first running `config.sh` with or without `-g`, building the kernel, and then running `run.sh` in a VM with root privileges and `PYTHONPATH` pointing at the net selftest helpers. After execution, an HTML coverage report may be emitted under `rds_logs/coverage`.

## Dependencies

The document assumes a kernel source tree, a suitable VM/run environment, RDS-TCP kernel support, network namespace support, veth, netem, optional gcov support, and the userspace dependencies enforced by `run.sh`.

## Integration Points

It links the configuration helper, runtime runner, Python workload, and optional coverage report into a single user workflow. The example uses `vng` to build and launch a VM.

## Risks

The usage text contains minor spelling mistakes, but the technical flow is clear. Coverage output only works when kernel config, compiler, gcov, and debugfs gcov data align.

## Test/Build Signals

The documented pass condition is RDS-TCP successfully recovering and matching the transmitted workload. Optional HTML coverage is expected under `tools/testing/selftests/net/rds/rds_logs/coverage/`.
