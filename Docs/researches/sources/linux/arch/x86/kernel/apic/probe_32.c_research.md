# Research: sources/linux/arch/x86/kernel/apic/probe_32.c

## Purpose
`probe_32.c` implements the 32-bit APIC driver probe layer and defines the default 32-bit logical-mode APIC driver.

## Important APIs/data structures
- `default_get_apic_id()`: decodes APIC IDs differently for xAPIC/extd-APICID vs old 4-bit modes.
- `apic_default`: default `struct apic` for 32-bit systems using logical destination mode and MMIO access.
- Global `struct apic *apic` initially points at `apic_default`.
- Probe/config helpers: `parse_apic()` and `x86_32_probe_apic()`.

## Control flow
- `parse_apic()` handles early `apic=<driver-name>` selection by scanning the registered APIC-driver table and installing the named driver if found.
- `x86_32_probe_apic()` selects the first driver whose `.probe()` succeeds unless a command-line selection already installed one.
- If no driver succeeds, the kernel panics because interrupt routing cannot proceed.

## Dependencies
- Uses the APIC driver registry (`__apicdrivers`..`__apicdrivers_end`) and `apic_install_driver()` from `init.c`.
- Reuses common logical-destination helpers from `apic_common.c` and send helpers from `ipi.c`.

## Integration points
- Provides the global default `apic` instance for 32-bit builds.
- Early parameter `apic=` doubles as both driver selector here and verbosity selector in `apic.c`; this file intentionally leaves unmatched strings for later parsing.

## Risks
- Driver ordering matters because the last-resort default driver always probes successfully.
- On 32-bit systems, APIC-ID decoding must handle old 4-bit formats as well as extended IDs.

## Test/build signals
- `early_param("apic", parse_apic)` is the main boot-time hook.
- The explicit panic path if no driver probes is a strong signal that this file sits on the critical boot path for x86-32 APIC initialization.
