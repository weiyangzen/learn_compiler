# Research: sources/linux/arch/mips/mti-malta/malta-init.c

## Purpose
Performs Malta early PROM/platform initialization: system-controller detection, PCI controller base setup, early console string construction, exception-vector installation, command-line/memory init, and SMP-mode registration.

## Important APIs/data structures
- `console_config()` parses `modetty0`, installs `earlycon`, and appends a `console=` argument when needed.
- `mips_nmi_setup()` and `mips_ejtag_setup()` copy exception vectors to board-specific locations.
- `mips_cpc_default_phys_base()` returns `CPC_BASE_ADDR`.
- `prom_init()` identifies `mips_revision_corid` and `mips_revision_sconid`, maps controller register windows, configures endianness/PCI I/O setup, initializes firmware state, probes CPC support, and registers SMP ops.
- Global exported platform controller bases include `_pcictrl_bonito`, `_pcictrl_gt64120`, and `_pcictrl_msc`.

## Control flow
`prom_init()` maps Bonito early so it can distinguish CORE_EMUL variants, derives the system-controller type, enters a controller-specific setup switch, then installs NMI/EJTAG vector callbacks and initializes firmware command line and memory. It optionally configures serial console defaults, probes CMP support, and chooses CPS, VSMP, or UP SMP ops in that order.

## Dependencies
Depends on Malta board headers, firmware helpers, exception-vector blobs, cache flushing, PCI config/register macros, and SMP registration helpers.

## Integration points
This is the early board entry point for Malta. Later setup files depend on the derived `mips_revision_sconid`, controller mappings, firmware state, and registered board exception handlers.

## Risks
Early controller detection and byte-swap setup are foundational. Mistakes here affect console visibility, PCI I/O reachability, and subsequent interrupt/memory initialization.

## Test/build signals
Signals include boot-time `pr_info` from console setup, the presence of controller-specific mapping code, and fallback registration of UP SMP ops when multiprocessor backends are unavailable.
