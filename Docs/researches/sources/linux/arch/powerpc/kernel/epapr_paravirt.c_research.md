# Research: sources/linux/arch/powerpc/kernel/epapr_paravirt.c

## Purpose
Implements early ePAPR paravirtualization discovery from the flat device tree and patches the assembly hypercall/idle stubs with hypervisor-provided instruction sequences.

## Important APIs/data structures
- Globals `epapr_paravirt_enabled` and `epapr_has_idle`.
- `early_init_dt_scan_epapr()`: scans DT nodes for `hcall-instructions` and `has-idle`.
- `epapr_paravirt_early_init()`: early scanning entrypoint.
- `epapr_idle_init()`: `postcore_initcall` that installs `epapr_ev_idle` into `ppc_md.power_save` when available.

## Control flow
- DT scanning looks for `hcall-instructions`; if absent it ignores the node.
- When present, it validates length, converts each big-endian instruction word, and patches both `epapr_hypercall_start` and `epapr_ev_idle_start` where applicable.
- Optional `has-idle` marks the idle hypercall as usable.
- Successful patching sets `epapr_paravirt_enabled`; later `epapr_idle_init()` swaps in the ePAPR idle routine.

## Dependencies
- Depends on OF/FDT scanning, text patching, cacheflush support, the machine descriptor, and assembly patch targets from `epapr_hcalls.S`.

## Integration points
- Runs during very early boot and modifies executable code before paravirtualized services are used.
- Updates `ppc_md.power_save`, affecting idle behavior on supported platforms.

## Risks
- Invalid DT instruction data causes early failure; the patch length is intentionally capped to the patch window size.
- This is self-modifying code in early boot, so cache coherency and patch target accuracy are critical.

## Test/build signals
- Build signals include successful linkage with text patching and OF/FDT support.
- Runtime signals are `epapr_paravirt_enabled` becoming true, patched hypercall stubs executing under the hypervisor, and `ppc_md.power_save` using `epapr_ev_idle` when `has-idle` is present.
