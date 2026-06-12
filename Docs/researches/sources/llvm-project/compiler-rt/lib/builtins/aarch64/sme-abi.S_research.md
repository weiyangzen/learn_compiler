# Research: sources/llvm-project/compiler-rt/lib/builtins/aarch64/sme-abi.S

## Purpose
Implements the standard AArch64 SME ABI support routines for querying SME state, saving/restoring ZA/ZT0 state, managing `TPIDR2_EL0`, and disabling ZA.

## Important APIs/Data Structures
Exports `__arm_sme_state`, `__arm_tpidr2_restore`, `__arm_tpidr2_save`, `__arm_za_disable`, `__arm_get_current_vg`, `__arm_sme_state_size`, `__arm_sme_save`, and `__arm_sme_restore`, plus private `do_abort`. Important state structures are the TPIDR2 block (`za_save_buffer`, `num_za_save_slices`, reserved bytes) and the internal save buffer with a VALID bit, optional ZT0 area, and ZA buffer.

## Control Flow
Feature bits are loaded from `__aarch64_cpu_features`. State query returns SME availability/state and TPIDR2. Save/restore routines validate alignment and reserved fields, use `str/ldr za[...]` for lazy ZA slices, handle SME2 ZT0 storage, manipulate `SVCR` with `smstart/smstop`, and abort on invalid ABI states.

## Dependencies
Includes `../assembly.h`, requires `.arch armv9-a+sme2`, CPU feature globals, SME system registers/instructions, CFI support, and external `abort`. Apple uses Mach-O page/pageoff symbol addressing.

## Integration Points
Integrated with compiler-generated calls for the Arm SME ABI and with compiler-rt startup CPU feature detection. Bare-metal builds may provide their own `__arm_sme_state` while using other routines.

## Risks
Risks are high because this code preserves architectural state across calls: mis-sized buffers, wrong feature bits, invalid TPIDR2 handling, missing streaming-mode transitions before abort, or CFI mistakes could corrupt ZA/ZT0 or break unwinding.

## Test/Build Signals
Build signals include assembler SME2 support, feature-global linkage, and target gating. ABI tests should cover SME absent/present, ZA active/dormant/off, TPIDR2 lazy-save paths, SME2 ZT0, misalignment aborts, and unwind metadata.
