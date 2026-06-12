# Research: sources/linux/drivers/hid/bpf/progs/XPPen__ArtistPro16Gen2.bpf.c

## Purpose

This HID-BPF program supports XP-Pen Artist Pro 14/16/19 Gen2 tablets. It rewrites the pen descriptor to correct eraser/secondary-button semantics, adjusts physical dimensions per product, fixes eraser reports when the stylus touches the tablet, and compensates X/Y coordinates for tilt-induced pen-coil offset.

## Important APIs/Data Structures

- `HID_BPF_CONFIG(...)` matches UGEE VID `0x28BD` with Gen2 PIDs `0x095A`, `0x095B`, and `0x096A`.
- `fixed_rdesc[]` is the 113-byte replacement report descriptor for report ID 7. It adds explicit Invert and Eraser bits while changing the original Eraser usage to Secondary Barrel Switch.
- `angle_offsets_horizontal_*[128]` and `angle_offsets_vertical_*[128]` are precomputed compensation tables for 14", 16", and 19" devices.
- `compensate_coordinates_by_tilt()` reads a 16-bit little-endian coordinate at a byte index, applies a tilt-dependent compensation, clamps to `[0, 32767]`, and writes the coordinate back.
- `hid_bpf_get_data()` gives access to descriptor/event memory, and `hctx->hid->product` selects product-specific physical dimensions and compensation tables.

## Control Flow

`hid_fix_rdesc_xppen_artistpro16gen2()` copies `fixed_rdesc` into the descriptor buffer, then patches the physical maximum bytes for the 14" or 19" models. The default descriptor values represent the 16" model.

`xppen_16_fix_angle_offset()` reads the 10-byte pen report, interprets bytes 8 and 9 as signed X/Y tilt, selects the compensation tables by product ID, and adjusts bytes 2-3 and 4-5 for X/Y coordinates.

`xppen_16_fix_eraser()` checks whether `data[1]` indicates tip switch, invert, and in-range are all set (`0x29`). If so, it XORs bits `0`, `3`, and `4` to convert a firmware `Tip Switch + Invert` contact report into an Eraser-only report.

`xppen_artist_pro_16_device_event()` runs coordinate compensation first and then eraser correction. `probe()` accepts only a 113-byte descriptor and rejects devices whose descriptor byte 17 is no longer the Eraser usage, which prevents attaching after an upstream/kernel descriptor fix has already landed.

## Dependencies

The file uses `vmlinux.h`, `hid_bpf.h`, `hid_bpf_helpers.h`, and `bpf_tracing.h`. It depends on HID-BPF struct-ops sections, HID helper kfuncs, `HID_IGNORE_EVENT` conventions even though this file does not suppress events, and kernel HID product metadata exposed through `hctx->hid`.

## Integration Points

`HID_BPF_OPS(xppen_artist_pro_16)` registers both descriptor and event callbacks. The replacement descriptor changes userspace-visible pen capabilities; the event callback mutates live input reports before the HID input layer processes them. Product-specific handling allows one object to cover three related tablets.

## Risks

Descriptor byte offsets for physical maximum patching are hard-coded and depend on `fixed_rdesc` layout. Compensation assumes report bytes 2-5 are 16-bit logical X/Y and bytes 8-9 are signed tilt values; malformed or changed firmware reports could cause incorrect coordinates. The compensation table uses empirical coil height and positive-angle tables, so user-visible calibration risk remains. The eraser fix relies on exact bit pattern `0x29`, which could miss or mis-handle alternate firmware encodings.

## Test/Build Signals

Build validation should compile the BPF object and verify all static tables are accepted by the verifier. Runtime checks should cover all three PIDs: descriptor size remains 113, product-specific physical maxima are patched correctly, tilt compensation clamps at coordinate boundaries, eraser contact reports transform as expected, and `probe()` rejects already-fixed descriptors where byte 17 is not `0x45`.
