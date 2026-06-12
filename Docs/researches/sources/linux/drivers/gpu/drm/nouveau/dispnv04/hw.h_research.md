# Research: sources/linux/drivers/gpu/drm/nouveau/dispnv04/hw.h

## Purpose

This header declares and inlines low-level NV04 display hardware access helpers. It exposes VGA, CRTC, RAMDAC, TMDS, palette, PLL, and state-save APIs used across the legacy Nouveau display backend.

## Important APIs/Data Structures

- `MASK()` and `XLATE()` help encode bitfields into legacy register fields.
- Prototypes include VGA accessors, owner/blanking helpers, PLL helpers, VGA font save/restore, and mode-state save/load functions.
- Inline MMIO helpers include `NVReadCRTC()`, `NVWriteCRTC()`, `NVReadRAMDAC()`, `NVWriteRAMDAC()`, `nv_read_tmds()`, and `nv_write_tmds()`.
- VGA CRTC/attribute/PRMVIO helper inlines abstract indexed register access.
- `NVVgaProtect()` and palette enable helpers control safe VGA programming.
- `nouveau_calc_arb()` is declared for FIFO arbitration calculations in `arb.c`.

## Control Flow

The header's inline helpers synchronously read and write NVIF MMIO or indexed VGA registers, applying per-head offsets or ownership rules. Higher-level code uses these helpers in mode preparation, save/restore, cursor programming, DAC/DFP routing, and palette updates.

## Dependencies

The header depends on `disp.h`, `nvreg.h`, Nouveau DRM/NVIF object access, BIOS PLL definitions, and device family/chipset helpers. Some helpers require the caller to have selected the correct head ownership on older two-head chips.

## Integration Points

Almost every NV04 display file includes this header. `crtc.c` uses it for register state programming, `cursor.c` for cursor registers, `dac.c` and `dfp.c` for RAMDAC/TMDS control, `hw.c` for implementations, and `arb.c` for exported arbitration declaration.

## Risks

Inline MMIO helpers make register writes easy to scatter across the backend, so ordering and head ownership are caller responsibilities. CR57/CR58 and palette access have non-obvious side effects. `MASK()`/`XLATE()` depend on field macro conventions and can silently encode wrong values if fields are malformed.

## Test/Build Signals

Build validation requires all NV04 display users to compile against the inline APIs. Runtime validation includes correct per-head register access on NV11/NV40-era hardware, successful TMDS programming, palette/gamma updates, cursor register writes, and state restore without cross-head corruption.
