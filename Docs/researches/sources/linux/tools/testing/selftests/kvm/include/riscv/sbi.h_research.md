# Research: sources/linux/tools/testing/selftests/kvm/include/riscv/sbi.h

## Purpose
Defines RISC-V SBI constants, PMU extension data, and ecall helpers for KVM selftests.

## Important APIs/data structures
SBI version/error constants, extension IDs, base and PMU function IDs, `union sbi_pmu_ctr_info`, `struct riscv_pmu_snapshot_data`, `struct sbiret`, PMU event/type/enumeration flags, `sbi_ecall()`, `guest_sbi_probe_extension()`, `sbi_mk_version()`, and `get_host_sbi_spec_version()`.

## Control flow
Guest code issues `sbi_ecall()` with extension/function IDs, then checks `struct sbiret` error/value fields. PMU tests configure counters and snapshots using the declared encodings.

## Dependencies
Uses Linux bit macros and RISC-V word-size conditionals.

## Integration points
Used by RISC-V `ucall.h` for selftest ucall exits and by SBI/PMU tests.

## Risks
SBI IDs are ABI constants. Snapshot struct sizing and counter arrays must match KVM/SBI expectations.

## Test/build signals
Runtime probes should skip unsupported SBI extensions; ecall failures return SBI error codes rather than host errno.
