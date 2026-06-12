# Research: sources/linux/arch/x86/kernel/cpu/cyrix.c

## Purpose
`cyrix.c` implements vendor-specific detection and initialization for Cyrix and NSC-branded x86 processors. It handles pre-CPUID and partially disabled-CPUID parts, decodes Cyrix DEVID registers, applies legacy performance and correctness workarounds, enables vendor extensions, and publishes model strings and synthetic capabilities to the generic CPU layer.

## Important APIs/Data Structures
- Low-level identification revolves around `__do_cyrix_devid()` / `do_cyrix_devid()`, which read Cyrix/NSC DIR registers by temporarily toggling CCR state.
- Global decode helpers include model-name arrays (`Cx86_model`, `Cx486_name`, etc.) and the `Cx86_dir0_msb` workaround state used for later slop handling.
- Initialization helpers include `check_cx686_slop()`, `set_cx86_reorder()`, `set_cx86_memwb()`, `geode_configure()`, `early_init_cyrix()`, `init_cyrix()`, `init_nsc()`, and `cyrix_identify()`.
- Registered vendors are `cyrix_cpu_dev` for `"CyrixInstead"` and `nsc_cpu_dev` for `"Geode by NSC"`.

## Control Flow
- Early identification may call `cyrix_identify()` even before CPUID is fully available. It uses the classic “5 divided by 2 preserves flags” test to detect Cyrix behavior on 486-class CPUs and, when needed, enables CPUID by programming CCR registers.
- `early_init_cyrix()` is a lightweight pass that sets synthetic MTRR-emulation capability (`X86_FEATURE_CYRIX_ARR`) for 6x86/6x86MX families.
- Full initialization in `init_cyrix()` first remaps Cyrix’s reused CPUID bit into `X86_FEATURE_CXMMX`, reads DIR registers, resets the 686 SLOP delay-loop bug if necessary, derives family/model/stepping and human-readable model names, and then runs family-specific fixups.
- MediaGX/Geode handling includes DMA/PIT-related platform quirks, possible TSC instability marking, write-back/reorder enabling, and Geode-specific CCR tuning.
- `init_nsc()` handles NSC-branded CPUs: GX-class parts reuse generic cache-size probing, while everything else falls back to the main Cyrix init path.

## Dependencies
- Depends on Cyrix-specific CCR/DIR register helpers from `asm/processor-cyrix.h`, CR0 helpers, PCI direct config access, ISA DMA quirks, TSC instability reporting, and generic CPU capability/bug helpers.
- Integrates through the shared `cpu_dev` interface from `cpu.h`.
- Some paths are gated by `CONFIG_PCI` because MediaGX workaround logic inspects companion PCI devices.

## Integration Points
- `common.c` can invoke `c_identify`, `c_early_init`, and `c_init` hooks from this file during boot and CPU reprobe.
- Capability bits set here (`CYRIX_ARR`, `CXMMX`, bug flags like `X86_BUG_COMA`) feed later generic feature filtering and mitigation logic.
- Delay calibration and TSC stability interact with timing subsystems outside the CPU directory.

## Risks
- The code targets very old hardware and relies on undocumented or loosely documented CCR/DIR behavior; small mistakes in register sequencing can misidentify CPUs or break execution.
- Some paths actively change processor behavior, such as enabling CPUID, write-back caching, memory reordering, or Geode power settings, so a wrong model decode can have functional consequences.
- Platform quirks such as MediaGX DMA and PIT handling depend on companion-chip assumptions made before the full PCI layer is running.

## Test/Build Signals
- Build signals include `CONFIG_PCI` affecting the MediaGX workaround path.
- Runtime validation signals are boot logs for CPUID enabling, delay-loop recalibration, MediaGX DMA workaround activation, and expected model-string formation.
- Correct feature reporting should show Cyrix-specific capabilities only on matching families, and affected 6x86 parts should carry the expected COMA bug flag.
