# Research: sources/linux/tools/testing/selftests/kvm/riscv/sbi_pmu_test.c

## Purpose
This RISC-V selftest validates KVM's SBI PMU virtualization. It covers PMU discovery, counter information, hardware and firmware counter access, event counting, snapshot shared memory, and local counter overflow interrupt handling.

## Important APIs/Data Structures
The guest uses `sbi_ecall()` with `SBI_EXT_PMU` functions such as `COUNTER_NUM`, `COUNTER_GET_INFO`, `COUNTER_CFG_MATCH`, `COUNTER_START`, `COUNTER_STOP`, `COUNTER_FW_READ`, and `SNAPSHOT_SET_SHMEM`. `ctrinfo_arr[]` caches `union sbi_pmu_ctr_info` entries, while `counter_mask_available` records valid logical counters. Snapshot tests use `struct riscv_pmu_snapshot_data` at `PMU_SNAPSHOT_GPA_BASE`. `struct test_args` carries disabled test bits and overflow interrupt count.

## Control Flow
Host-side `main()` parses `-t` and `-n`, then runs selected basic, event, snapshot, and overflow test VMs. Basic tests probe SBI PMU, enumerate counters, verify hardware CSR access traps through the illegal instruction handler, and exercise firmware counter reads. Event tests configure CPU cycles and instructions, start and stop counters, check values increase, and verify reinitialization. Snapshot tests map a shared page, initialize it through SBI, and use snapshot start/stop flags. Overflow tests enable the PMU overflow interrupt, initialize counters near `ULONG_MAX`, wait for overflow, and assert the guest IRQ handler observes the overflow mask.

## Dependencies
The file depends on RISC-V KVM selftest helpers, SBI definitions, timer helpers for delay conversion, ucall support, and guest exception/interrupt vector installation. Overflow testing requires the `KVM_RISCV_ISA_EXT_SSCOFPMF` ISA extension and SBI PMU snapshot support from SBI spec version 2.0 or later.

## Integration Points
The host creates fresh one-VCPU VMs per test mode and uses `__vcpu_has_sbi_ext()` and `__vcpu_has_isa_ext()` to gate unavailable features. Guest globals such as snapshot addresses, timer frequency, interrupt counts, and test arguments are synchronized into guest memory before execution.

## Risks
Counter layout can have gaps, so code must only use counters returned by `COUNTER_GET_INFO`. Overflow behavior is platform-sensitive; the comments note QEMU supports overflow for cycles and instructions, but other platforms may not. Illegal instruction validation assumes trapped CSR operations are HPM counter reads, so changes in guest compiler output or CSR helper implementation could affect the check.

## Test/Build Signals
The test prints PASS messages per selected mode. It skips when SBI PMU, snapshot requirements, or Sscofpmf are unavailable. Guest assertions report failures through ucall aborts, including incorrect counter values, unsupported required events, missing overflow interrupts, or bad snapshot state.
