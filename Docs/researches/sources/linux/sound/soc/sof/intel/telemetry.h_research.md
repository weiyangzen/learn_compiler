# Research: sources/linux/sound/soc/sof/intel/telemetry.h

## Purpose
This header defines the Intel Xtensa architecture block embedded in IPC4 telemetry debug slots and declares the Intel telemetry dump helper.

## Important APIs/data structures
`struct xtensa_arch_block` is a packed layout containing SoC identifier, version, toolchain, program counter, exception cause/address, SAR, PS, SCOMPARE1, AR register array, and loop registers. `sof_ipc4_intel_dump_telemetry_state()` is declared for platform debug dump code.

## Control flow
The header has no executable control flow. Its packed structure layout is consumed by `telemetry.c`, which reads the block directly from firmware-provided mailbox/debug-slot memory and converts it to SOF Xtensa oops data.

## Dependencies
The header includes `../ipc4-telemetry.h` for IPC4 telemetry slot structures and Xtensa register count definitions. It relies on kernel integer typedefs and packed structure attributes provided through included kernel/SOF headers.

## Integration points
The structure is the ABI boundary between Intel firmware telemetry and host crash-dump decoding. The declared dump function is exported from `telemetry.c` for Intel HDA common users.

## Risks
Because the structure is packed and read from firmware memory, any firmware-side layout change must be coordinated with this host definition. The AR register array length must match `XTENSA_CORE_AR_REGS_COUNT`. Misaligned or incompatible telemetry can produce invalid crash diagnostics.

## Test/build signals
Build success confirms dependent IPC4 telemetry definitions are present. Runtime validation is indirect: telemetry dumps should report valid SoC/toolchain/header values and produce meaningful Xtensa oops and stack output.
