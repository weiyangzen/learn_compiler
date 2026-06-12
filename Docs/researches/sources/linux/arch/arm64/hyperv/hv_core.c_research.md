# Research: sources/linux/arch/arm64/hyperv/hv_core.c

## Purpose
This file provides the low-level arm64 Hyper-V utility routines that actually issue hypercalls, read and write VP registers, and report kernel crashes to the Hyper-V host.

## Important APIs/Data Structures
- Exported interfaces are `hv_do_hypercall`, `hv_do_fast_hypercall8`, `hv_do_fast_hypercall16`, `hv_set_vpreg`, `hv_get_vpreg_128`, `hv_get_vpreg`, and `hyperv_report_panic`.
- Hypercalls use `arm_smccc_1_1_hvc` or `arm_smccc_1_2_hvc` with Hyper-V-specific function IDs and call encodings.
- `struct hv_get_vp_registers_output` is the output shape for 128-bit VP register reads.

## Control Flow
- `hv_do_hypercall` converts optional input/output buffers from virtual to physical addresses and issues the general Hyper-V HVC.
- The fast hypercall helpers encode the hypercall code with `HV_HYPERCALL_FAST_BIT` and pass arguments directly in registers, avoiding buffer translation.
- `hv_set_vpreg` uses the Hyper-V fast VP register hypercall path and `BUG_ON`s if the host reports failure, treating it as unrecoverable guest environment corruption.
- `hv_get_vpreg_128` uses the SMCCC 1.2 register-rich calling convention so it can retrieve return values from registers beyond `x3`.
- `hyperv_report_panic` reports a panic only once, chooses a small set of crash values to publish via VP registers, and then notifies Hyper-V that crash data is available.

## Dependencies
- Uses `linux/arm-smccc.h`, `virt_to_phys`, Hyper-V interface definitions from `hyperv/hvhdk.h`, and arm64 Hyper-V register definitions from `asm/mshyperv.h`.
- Relies on `hv_result_success` to interpret Hyper-V completion status.

## Integration Points
- Exported symbols are used by the higher-level Hyper-V initialization code and by generic Hyper-V subsystems elsewhere in the kernel.
- Panic reporting integrates with both the `die` and `panic` paths and complements the newer `hv_kmsg_dump()` mechanism mentioned in comments.
- VP register helpers are foundational for querying host features and setting guest identity.

## Risks
- `BUG_ON` in VP register helpers intentionally turns host-call failures into kernel crashes; this is acceptable for guest integrity but high-impact if host behavior changes.
- Hypercall input/output addresses are translated with `virt_to_phys`, so callers must only pass suitable memory.
- Panic reporting intentionally limits information to a few registers, which may not be enough for detailed postmortem analysis if the richer dump path is disabled.

## Test/Build Signals
- Build-time signals include successful resolution of Hyper-V headers and SMCCC helper APIs.
- Runtime validation requires booting under Hyper-V and successfully issuing hypercalls or reading VP registers.
- Crash-reporting behavior is only exercised in failure paths, so comments indicate expected interaction with the broader Hyper-V panic infrastructure rather than ordinary tests.
