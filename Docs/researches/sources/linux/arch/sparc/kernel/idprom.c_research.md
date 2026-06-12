# Research: sources/linux/arch/sparc/kernel/idprom.c

## Purpose
Loads the SPARC IDPROM into kernel memory, validates its format/checksum, exposes the platform MAC address, and prints a human-readable machine type during boot.

## Important APIs/Data Structures
- Global exported pointer `idprom` points at the local `idprom_buffer`.
- `calc_idprom_cksum()` computes the bytewise XOR checksum over the IDPROM payload.
- `display_system_type()` maps the machine type to a known name on SPARC32 systems.
- Public interfaces are `arch_get_platform_mac_address()` and `idprom_init()`.

## Control Flow
- `idprom_init()` fetches the IDPROM with `prom_get_idprom()`, points `idprom` at the local copy, and checks format byte and checksum.
- It prints warnings for unknown format or checksum mismatch, emits a machine-type description, and logs the Ethernet address.
- `arch_get_platform_mac_address()` simply returns the address embedded in the IDPROM.

## Dependencies
- Uses PROM interfaces and the IDPROM/machine-model definitions from architecture headers.
- SPARC32-only machine-type display depends on `asm/machines.h`.

## Integration Points
- Early boot identity/probing path.
- Supplies the platform MAC address to later networking/platform code.

## Risks
- Invalid PROM data only generates warnings; later code may still consume a questionable MAC or machine type.
- The machine-type table is static and partial, so unknown systems degrade to warning output.

## Test/Build Signals
- Build signal is successful export of `idprom`.
- Runtime signals are boot-time logs showing type and Ethernet address, with warnings if PROM contents are inconsistent.
