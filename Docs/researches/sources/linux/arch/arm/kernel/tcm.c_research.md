# Research: sources/linux/arch/arm/kernel/tcm.c

## Purpose
This file discovers, maps, initializes, and allocates ARM TCM (Tightly Coupled Memory) banks for both instruction and data TCM.

## Important APIs/data structures
- Allocation API: `tcm_alloc()`, `tcm_free()`, `tcm_dtcm_present()`, `tcm_itcm_present()`.
- Initialization: `tcm_init()`, `setup_tcm_bank()`, `setup_tcm_pool()`.
- Secure-world fallback trap: `tcm_handler()` and `tcm_hook`.
- Core state: `tcm_pool`, `dtcm_present`, `itcm_present`, `dtcm_end`, `itcm_end`, resource/map descriptors for DTCM/ITCM.

## Control flow
`tcm_init()` first rejects pre-ARMv5 CPUs, then reads `TCMTR` status. It temporarily registers an undefined-instruction hook so secure-world-denied TCM register reads can safely return zero instead of crashing. It enumerates DTCM and ITCM banks, repositions and enables each via `setup_tcm_bank()`, validates that compiled linker sections fit, reserves and maps the resulting memory windows, and copies linked DTCM/ITCM contents into place. Presence flags are set only if usable capacity exists.

Later, `setup_tcm_pool()` creates a `gen_pool` allocator and adds the unused remainder of any discovered DTCM/ITCM ranges so clients can allocate from TCM at runtime.

## Dependencies
- CP15 TCM status/configuration registers.
- Generic resource, iotable, and genalloc infrastructure.
- Linker-defined section symbols for TCM-resident code/data.
- Undef-hook support from `traps.c`.

## Integration points
- Exports runtime allocation helpers to other ARM code.
- Integrates with linker script placement of `__sdtcm_data`/`__sitcm_text` sections.
- Handles TrustZone-secured TCM access gracefully via temporary undefined-instruction emulation.

## Risks
- TCM sizing and bank programming are hardware-specific and limited here to v6-compatible `TCMTR` formats.
- Overlarge linked TCM sections are only diagnosed at runtime.
- Mapping or copy mistakes can corrupt execution-critical tightly coupled regions.

## Test/build signals
- Config/runtime signal comes from boot logs describing discovered/moved TCM banks.
- `core_initcall(setup_tcm_pool)` and exported allocation APIs indicate downstream consumers may depend on successful initialization.
