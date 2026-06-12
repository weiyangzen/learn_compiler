# Research: sources/linux/arch/arm/probes/kprobes/checkers-arm.c

## Purpose
This file provides ARM-state decode checker callbacks that annotate candidate probed instructions with stack-usage and register-usage metadata. The metadata is later used to reject unsafe probes and to decide whether an optimized probe can execute the original instruction directly.

## Important APIs/Data Structures
- `arm_check_stack()` is a secondary decoder that classifies stack effects for ARM store and block-transfer instructions.
- `arm_stack_checker[]` attaches `arm_check_stack()` to selected `PROBES_*` action IDs.
- `arm_check_regs_nouse()`, `arm_check_regs_normal()`, `arm_check_regs_ldmstm()`, `arm_check_regs_mov_ip_sp()`, and `arm_check_regs_ldrdstrd()` derive `asi->register_usage_flags` for different instruction families.
- `arm_regs_checker[]` maps those register-usage checkers onto the ARM action enum space.

## Control Flow
When `decode.c` reaches a matching ARM action, it runs any configured checker arrays before finalizing the decode. For stack analysis, `arm_check_stack()` decodes only the subset of store and LDM/STM forms relevant to stack growth. It delegates stack-size extraction to the generic checker action table in `checkers-common.c`, returning fixed byte counts, unknown usage, or none.

Register usage checkers populate a bitmask of architectural registers touched by the probed instruction. Most instructions derive that mask from the `REGS(...)` metadata embedded in the matching decode header. Special cases extend or replace the default behavior for block transfers, `mov ip, sp`, and LDRD/STRD paired registers.

## Dependencies
- Shared decode-table machinery from `decode.h`.
- ARM action enum values and decode metadata from `decode-arm.h`.
- Shared checker action table declarations from `checkers.h`.

## Integration Points
- `actions-arm.c` exports `arm_stack_checker` and `arm_regs_checker` via `kprobes_arm_checkers`.
- `decode.c` initializes `stack_space` and `register_usage_flags`, then lets these checkers refine them.
- `opt-arm.c` uses the resulting metadata to decide if a probed instruction can be directly re-executed in an optimized probe template.
- `core.c` rejects instructions with negative or excessive `stack_space`.

## Risks
- Stack analysis intentionally under-approximates by marking hard cases as unknown. If the classification is too permissive, probes near the exception stack handling paths could become unsafe.
- `arm_check_regs_normal()` derives usage solely from the decode header nibble description; a mismatch between table metadata and actual operand semantics can yield unsafe optimization decisions.
- LDRD/STRD paired-register handling is easy to undercount without the dedicated checker.

## Test/Build Signals
- `test-core.c` coverage logic uses decode register metadata extensively, which indirectly exercises the assumptions used here.
- ARM instruction tests include many stack-touching store and block transfer forms that should validate `stack_space` decisions during probe registration.
