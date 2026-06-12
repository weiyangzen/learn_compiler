# Research: sources/linux/drivers/acpi/spcr.c

## Purpose
Parses the ACPI SPCR table to derive the preferred serial console and optional early console configuration. It also detects specific UART firmware/hardware errata and adjusts the console description accordingly.

## Important APIs/data structures
- Global `bool qdf2400_e44_present`, exported for UART drivers that need the Qualcomm erratum 44 workaround.
- Erratum detectors:
  - `qdf2400_erratum_44_present()`
  - `xgene_8250_erratum_present()`
- Main entry point:
  - `acpi_parse_spcr(bool enable_earlycon, bool enable_console)`

## Control flow
- `acpi_parse_spcr()` bails out if ACPI is disabled or SPCR is absent.
- It selects IO type from the Generic Address Structure:
  - `io` for system IO
  - `mmio`, `mmio16`, or `mmio32` for memory-mapped access widths
- It maps SPCR interface types to console driver names such as `pl011`, `uart`, or `sbi`.
- It derives the baud rate from `precise_baudrate` or legacy SPCR baud-rate encodings, with `0` meaning “preconfigured”.
- If Qualcomm erratum 44 matches, it sets `qdf2400_e44_present` and changes the console name to `qdf2400_e44` for SPCR-driven earlycon.
- If the X-Gene erratum matches, it forces `mmio32` and suppresses baud-rate programming.
- It formats the console option string, logs it, optionally calls `setup_earlycon()`, optionally calls `add_preferred_console()`, then releases the table.

## Dependencies
- ACPI table access through `acpi_get_table()` / `acpi_put_table()`.
- Console registration APIs `setup_earlycon()` and `add_preferred_console()`.
- ACPI SPCR and DBG2 interface constants from kernel ACPI headers.

## Integration points
- Intended to be called by architecture init code once the system has chosen ACPI over DT.
- The exported Qualcomm erratum flag is consumed by UART driver probe paths, not just console setup.
- `scan.c` separately inspects SPCR for UART hiding when STAO requests it, so SPCR affects both console setup and namespace enumeration policy.

## Risks
- Unsupported interface types or baud encodings return `-ENOENT`, leaving console setup to other mechanisms.
- Access-width and OEM-string heuristics are firmware-dependent; bad SPCR contents can still yield a misleading console specification.
- The code assumes a small fixed option buffer (`opts[64]`), though the formatted payload is constrained by known SPCR fields.

## Test/build signals
- Build signal: `__init` helper used during architecture bring-up rather than by a driver module.
- Runtime signals:
  - logs SPCR version warnings, malformed access-width warnings, and the final console option string.
  - returns `-ENOENT` when no usable SPCR-backed console can be derived.
