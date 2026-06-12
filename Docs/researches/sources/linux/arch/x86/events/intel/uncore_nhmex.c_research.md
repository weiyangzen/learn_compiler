# Research: sources/linux/arch/x86/events/intel/uncore_nhmex.c

## Purpose
`uncore_nhmex.c` provides Nehalem-EX and Westmere-EX specific uncore PMU descriptions. It defines the Ubox/Cbox/Bbox/Sbox/Mbox/Rbox/Wbox register layouts, event formats, shared-register allocation logic for complex boxes, and the CPU-family init hook that publishes the correct uncore type array to the generic uncore runtime.

## Important APIs/Data Structures
- A large set of `NHMEX_*` register and bit-mask macros encode the MSR layout for each uncore block type and the semantics of their event selector fields.
- Common MSR box/event ops are factored through `nhmex_uncore_msr_init_box()`, `...exit_box()`, `...disable_box()`, `...enable_box()`, and `nhmex_uncore_msr_enable_event()`, assembled with `NHMEX_UNCORE_OPS_COMMON_INIT()`.
- Per-box `struct intel_uncore_type` objects define the uncore blocks: `nhmex_uncore_ubox`, `cbox`, `bbox`, `sbox`, `mbox`, `rbox`, and `wbox`.
- Bbox and Sbox use `hw_config` plus generic shared-register allocation via `uncore_get_constraint()`/`uncore_put_constraint()` to manage match/mask-style extra MSRs.
- Mbox uses a custom extra-register table (`nhmex_uncore_mbox_extra_regs`) and specialized helpers `nhmex_mbox_get_shared_reg()`, `nhmex_mbox_get_constraint()`, `nhmex_mbox_hw_config()`, and `nhmex_mbox_msr_enable_event()` to share filter, DSP/ISS/PLD/PGT/MAP, and ZDP control state across events.
- Rbox similarly uses custom `nhmex_rbox_get_constraint()`, `nhmex_rbox_hw_config()`, `nhmex_rbox_alter_er()`, and `nhmex_rbox_msr_enable_event()` logic to multiplex paired events and port-specific extra registers.
- `uncore_nhmex` is a runtime boolean that distinguishes Nehalem-EX from Westmere-EX, mainly for ZDP field layout and default event descriptions.

## Control Flow
- `nhmex_uncore_cpu_init()` is the entrypoint called by `uncore.c` for Nehalem-EX or Westmere-EX systems. It sets `uncore_nhmex`, swaps Mbox event descriptions for Westmere-EX when needed, clamps Cbox count to the number of cores per package, and publishes `nhmex_msr_uncores`.
- During generic PMU registration in `uncore.c`, each `struct intel_uncore_type` from this file is turned into one or more PMUs with the ops and format groups defined here.
- Basic boxes use the common enable/disable path: box init enables package/global control, event enable writes extra registers if needed and then sets the block-specific enable bit in the event selector MSR.
- Bbox `hw_config()` interprets event selector bits to decide whether match/mask registers are used and, if so, fills `event->hw.extra_reg` and `branch_reg` with the appropriate MSRs and configs.
- Sbox `hw_config()` only attaches extra registers for a specific programmable event. Its enable path writes match and mask state, then arms the event selector.
- Mbox control flow is the most complex. `nhmex_mbox_hw_config()` matches the event encoding against the extra-register table, packs up to two extra register indices/MSR addresses into `event->hw.extra_reg`, and optionally adds address-match state in `branch_reg`. At scheduling time `nhmex_mbox_get_constraint()` tries to reserve compatible shared-register state, including alternate ZDP subfields for functionally equivalent events. At enable time `nhmex_mbox_msr_enable_event()` writes the resolved shared configs and finally enables the event.
- Rbox scheduling works similarly but around event pairs and port-local extra registers. `nhmex_rbox_get_constraint()` may flip to a functionally equivalent paired event if the preferred shared register is occupied, mutating the event encoding via `nhmex_rbox_alter_er()`.

## Dependencies
- Depends on the generic uncore core in `uncore.c` through `struct intel_uncore_type`, shared-register helpers, generic event constraints, and MSR counter reads.
- Uses x86 MSR access and CPU model identification (`boot_cpu_data.x86_vfm`).
- Relies on perf/x86 extra register machinery from `../perf_event.h` through `hw.extra_reg`, `hw.branch_reg`, and `EVENT_EXTRA_REG` definitions.

## Integration Points
- Supplies the Nehalem-EX/Westmere-EX backend selected by `uncore.c` through `nhmex_uncore_cpu_init()`.
- Reuses the generic uncore runtime for PMU registration, event scheduling, and hrtimer polling, but overrides constraint handling for boxes with shared sideband registers.
- Exposes event format and canned event descriptions through sysfs via the generic PMU registration path.

## Risks
- The Mbox and Rbox shared-register allocation logic mutates event encodings to find compatible hardware subfields. Bugs there can silently program the wrong event while still appearing schedulable.
- Shared-register reference counts use packed atomic fields for some subregisters; mistakes in bit allocation or cleanup would create hard-to-debug aliasing between events.
- Several block types depend on exact MSR spacing, pairwise counter-control relationships, and model-specific layout differences between NHMEX and WSMEX.
- The file contains many per-box special cases but no local tests; regressions would surface only when targeting relatively old server platforms.

## Test/Build Signals
- Build signals: compilation depends on perf extra-register macros, generic uncore helpers, and x86 MSR accessors. The type array must remain compatible with `uncore.c`.
- Runtime signals: working sysfs PMUs for `ubox`, `cbox`, `bbox`, `sbox`, `mbox`, `rbox`, and `wbox`; successful scheduling of events with extra MSR state; absence of empty-constraint failures for valid paired or shared-register events.
- Practical validation would focus on pair/event remapping behavior, event alias descriptions differing between NHMEX and WSMEX, and correct handling of match/mask-enabled events.
