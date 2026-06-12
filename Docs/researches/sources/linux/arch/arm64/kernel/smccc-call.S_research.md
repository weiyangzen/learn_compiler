# Research: sources/linux/arch/arm64/kernel/smccc-call.S

## Purpose
- Provides arm64 assembly entry points for ARM SMCCC SMC and HVC calls.
- Supports both the classic result structure ABI and the SMCCC 1.2 register block ABI.

## Important APIs/Data Structures
- `__arm_smccc_smc` and `__arm_smccc_hvc` execute `smc #0` or `hvc #0`.
- `arm_smccc_1_2_smc` and `arm_smccc_1_2_hvc` marshal `x0-x17` through `struct arm_smccc_1_2_regs`.
- `struct arm_smccc_res` offsets are used to store returned `x0-x3`.
- `struct arm_smccc_quirk` handling supports `ARM_SMCCC_QUIRK_QCOM_A6` by preserving `x6`.

## Control Flow
- The `SMCCC` macro performs the trap instruction, stores returned registers into the caller-provided result buffer, optionally writes quirk state, and returns.
- The `SMCCC_1_2` macro saves temporary state, loads `x0-x17` from the argument block, executes the trap, then writes `x0-x17` back to the result block.

## Dependencies
- Depends on `linux/arm-smccc.h` for structure layout offsets and quirk IDs.
- Uses assembler helper macros and standard AArch64 calling convention assumptions.

## Integration Points
- Exported symbols are the architecture backend used by generic SMCCC call wrappers elsewhere in the kernel.
- Firmware interfaces such as PSCI or vendor hypervisor services ultimately rely on these entry points.

## Risks
- Offset drift between assembly and the C structure definitions would silently corrupt arguments or results.
- Quirk handling is intentionally narrow; missing vendor quirks here would surface as firmware call breakage elsewhere.
- The 1.2 path relies on register preservation around `x19`; careless edits can violate the ABI.

## Test/Build Signals
- All four callable entry points are `EXPORT_SYMBOL`, indicating cross-subsystem linkage.
- The file is small but ABI-sensitive: successful build only proves offsets exist, not that firmware interactions are correct.
- Separate classic and 1.2 entry points show ongoing compatibility requirements across SMCCC revisions.
