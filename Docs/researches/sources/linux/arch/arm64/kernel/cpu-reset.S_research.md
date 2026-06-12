# Research: sources/linux/arch/arm64/kernel/cpu-reset.S

## Purpose
- Implements the low-level ARM64 CPU soft-restart path used by kexec and similar reset flows.

## Important APIs/data structures
- `cpu_soft_restart(el2_switch, entry, arg0, arg1, arg2)` is the sole exported routine.

## Control flow
- The function executes from the identity-mapped text section, programs `sctlr_el1` to disable translation after any required MMU workaround, optionally issues `HVC_SOFT_RESTART` when an EL2 switch is requested, then branches to the provided physical entry point with three arguments.

## Dependencies
- Depends on linker placement in `.idmap.text`, system register definitions, assembler helpers, and the hypercall numbers from `asm/virt.h`.

## Integration points
- Used by higher-level restart and kexec logic that needs to put the CPU into a reset-like state before jumping into a new kernel image.

## Risks
- This path runs with the MMU being turned off, so address assumptions and section placement are critical.
- The EL2-switch hypercall contract must match the hyp stub implementation exactly because there is no recovery path after the `hvc`.

## Test/build signals
- Build signal is successful assembly and inclusion in KEXEC-enabled images; runtime validation comes from reboot or kexec flows.
