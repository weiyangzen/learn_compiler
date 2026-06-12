# Research: sources/linux/arch/arm/mm/proc-arm9tdmi.S

## Purpose
Defines a minimalist noMMU processor description for ARM9TDMI and the P2001 variant, with nearly all MM hooks implemented as stubs.

## Important APIs/Data Structures
- Stub hooks: `cpu_arm9tdmi_proc_init`, `cpu_arm9tdmi_do_idle`, `cpu_arm9tdmi_dcache_clean_area`, `cpu_arm9tdmi_switch_mm`, `cpu_arm9tdmi_proc_fin`, and `cpu_arm9tdmi_reset`.
- `arm9tdmi_proc_info` macro emits descriptors for ARM9TDMI and P2001.
- `define_processor_functions arm9tdmi, dabort=nommu_early_abort, pabort=legacy_pabort, nommu=1`.

## Control Flow
- The runtime path is intentionally empty; every hook returns immediately.
- `__arm9tdmi_setup()` is also a no-op.
- The file's main function is to register CPU IDs and HWCAP values against the shared stub processor-function table.

## Dependencies
- Shared macro generation from `proc-macros.S`.
- No dependence on MMU/user/TLB helper tables because the descriptor leaves those slots zeroed.

## Integration Points
- Binds old ARM9TDMI-class IDs into the generic ARM CPU-detection machinery.
- Connects to noMMU abort handling through `legacy_pabort`.

## Risks
- This is only safe for platforms where no additional cache, idle, or protection setup is required.
- Overmatching a derivative core that actually needs setup work would fail silently at first because the stubs always succeed.

## Test/Build Signals
- Build validation is mostly the presence of the two `proc_info` entries.
- Runtime validation is successful early boot on ARM9TDMI-style noMMU systems.
