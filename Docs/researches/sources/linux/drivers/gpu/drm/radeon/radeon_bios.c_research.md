# Research: sources/linux/drivers/gpu/drm/radeon/radeon_bios.c

## Purpose

This file locates, reads, validates, and classifies the radeon video BIOS image. It tries ACPI, platform, PCI ROM BAR, VRAM, and disabled-ROM register-sequencing fallbacks, then verifies the ROM signature and identifies AtomBIOS versus legacy COMBIOS.

## Important APIs/Data Structures

- `radeon_get_bios()` is the public entry point and fills `rdev->bios`, `rdev->bios_header_start`, and `rdev->is_atom_bios`.
- Primary read helpers include `igp_read_bios_from_vram()`, `radeon_read_bios()`, and `radeon_read_platform_bios()`.
- ACPI helpers include `radeon_atrm_get_bios()` for ATRM chunk retrieval on dual-GPU systems and `radeon_acpi_vfct_bios()` for UEFI VFCT table images.
- Disabled-ROM fallbacks include `ni_read_disabled_bios()`, `r700_read_disabled_bios()`, `r600_read_disabled_bios()`, `avivo_read_disabled_bios()`, `legacy_read_disabled_bios()`, and dispatcher `radeon_read_disabled_bios()`.
- Validation uses the `0x55 0xaa` ROM signature, x86 BIOS marker checks through `RBIOS*` accessors, and the BIOS header magic `"ATOM"` or `"MOTA"`.

## Control Flow

- `radeon_get_bios()` tries sources in order: ATRM, ACPI VFCT, IGP VRAM copy, PCI ROM BAR, disabled-ROM access, and platform ROM. It fails if no source returns a valid pointer.
- For PCI ROM BAR reads, `radeon_read_bios()` maps the ROM with `pci_map_rom()`, checks the signature, allocates a kernel copy, copies from I/O memory, and unmaps the ROM.
- IGP VRAM reads map the start of VRAM and copy a 256 KiB ROM image if the signature is present, covering systems where an integrated GPU ROM is embedded in system BIOS.
- Disabled-ROM readers save family-specific display, bus, ROM, PLL, GPIO, and VGA registers; enable ROM access and disable conflicting VGA/display behavior; call `radeon_read_bios()`; then restore all saved registers.
- VFCT parsing walks ACPI VFCT image entries, bounds-checks each header and image, matches PCI bus/device/function/vendor/device, and duplicates the matching VBIOS content.
- Final validation rejects missing signatures, non-x86 BIOS ROMs, missing BIOS header offset, and frees failed BIOS images before returning false.

## Dependencies

- Depends on Linux PCI ROM mapping, ACPI table/method APIs, I/O remapping, allocation, and endian-safe BIOS access macros.
- Uses radeon family flags and register macros from `radeon.h` and `radeon_reg.h` to choose and execute disabled-ROM sequences.
- Uses AtomBIOS/COMBIOS headers indirectly through ROM header offsets and magic detection.
- ACPI paths are compiled conditionally under `CONFIG_ACPI`; non-ACPI builds provide false-returning stubs.

## Integration Points

- Early device initialization depends on this file before AtomBIOS or COMBIOS parsing can initialize display, clocks, and power state.
- Hybrid/PX systems may rely on ACPI ATRM or VFCT when the discrete GPU ROM BAR is inaccessible.
- IGP and secondary-card boot scenarios rely on VRAM or disabled-ROM fallbacks when normal PCI ROM mapping fails.
- Later code reads `rdev->is_atom_bios` to choose AtomBIOS versus COMBIOS clock and display paths.

## Risks

- Disabled-ROM reads temporarily reprogram hardware registers. Any missed restore path can leave display, ROM clock, VGA, GPIO, or power-management state altered.
- Some loops wait for PLL status bits without explicit timeouts, which could hang on broken hardware.
- BIOS image size is often assumed to be 256 KiB in fallback paths; unusual ROM sizes may be truncated or over-allocated.
- ACPI-provided images are trusted after structural checks; malformed firmware can still provide invalid BIOS contents that are later rejected.
- `radeon_get_bios()` frees invalid images, so callers must not use `rdev->bios` after false returns.

## Test/Build Signals

- Build signal: register constants and ACPI VFCT/ATRM structures must be available for configured platforms.
- Probe signal: successful initialization logs whether an ATOM or COM BIOS was detected.
- Failure signal: logs include `Unable to locate a BIOS ROM`, incorrect BIOS signature, non-x86 BIOS rejection, and broken VFCT table diagnostics.
- Hardware signal: booting primary, secondary, IGP, and hybrid configurations exercises different source-order branches.
