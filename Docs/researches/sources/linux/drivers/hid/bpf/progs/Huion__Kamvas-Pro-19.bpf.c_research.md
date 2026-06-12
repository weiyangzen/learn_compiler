# Research: sources/linux/drivers/hid/bpf/progs/Huion__Kamvas-Pro-19.bpf.c

## Purpose

This HID-BPF program fixes Huion Kamvas Pro 19 and Pro 27 pen/touch descriptors and event semantics. It corrects a misdeclared second stylus button, adds a button usage for the third button, handles two known descriptor sizes across firmware generations, and disambiguates the third button from real eraser/invert mode in pen events.

## Important APIs/Data Structures

- `HID_BPF_CONFIG` binds USB Huion VID `0x256c` with PIDs `0x006b` and `0x006c` in the multitouch Windows 8 HID group.
- `fixed_rdesc` is a full replacement descriptor that preserves pen, touch, feature, and newer pointer sections while correcting stylus button usage layout.
- Size constants `PRE_240524_RDESC_SIZE`, `PRE_240524_RDESC_FIXED_SIZE`, `FW_240524_RDESC_SIZE`, and `FW_240524_RDESC_FIXED_SIZE` select which portion of the replacement descriptor to return.
- State booleans `prev_was_out_of_range` and `in_eraser_mode` distinguish a real eraser transition from a third-button press encoded on the invert bit.
- Device name constants and `TEST_PREFIX` keep the probe restricted to the intended tablets, including uhid tests.

## Control Flow

- `hid_fix_rdesc_huion_kamvas_pro_19()` copies either the full fixed descriptor for firmware `240524` layouts or the pre-firmware fixed portion for older `328` byte descriptors.
- `kamvas_pro_19_fix_3rd_button()` ignores non-pen report IDs, tracks out-of-range reports, and marks eraser mode only when invert follows an out-of-proximity event.
- Outside eraser mode, the hook copies the physical third button's invert bit into the newly exposed button bit, then clears the invert bit so userspace does not see false eraser/invert activity.
- `probe()` rejects unknown descriptor sizes, already-fixed descriptors where offset `17` no longer has Secondary Tip Switch, and device names outside the Pro 19/27 pair.

## Dependencies

- HID-BPF context allocation/release is used in `probe()` to inspect `hctx->hid->name`.
- `hid_bpf_get_data()` provides mutable report descriptor and event buffers.
- BPF builtins provide descriptor copying and name comparison.
- The program depends on stable pen report ID `0x0a` and stable descriptor offsets for compatibility checks.

## Integration Points

- Hooks into HID-BPF descriptor fixup and device event stages through `HID_BPF_OPS(huion_Kamvas_pro_19)`.
- Exposes the third stylus button as a normal button usage that Linux can report separately from eraser mode.
- Supports both real hardware names and uhid test names prefixed with `uhid test `.
- Coordinates with the existing HID multitouch stack by preserving the touch-screen descriptor content in `fixed_rdesc`.

## Risks

- Name and descriptor-offset checks are intentionally strict; renamed hardware or changed descriptors may fail to bind.
- The eraser disambiguation relies on the observed sequence where real eraser entry follows an out-of-range report.
- Returning `PRE_240524_RDESC_FIXED_SIZE` rather than the whole `fixed_rdesc` is firmware-specific and must be revisited if descriptor sections shift.
- The probe has an unreachable `return 0` after returning `ctx->retval = -EINVAL`, which is harmless but easy to misread.

## Test/Build Signals

- Build signal: BPF compilation must accept the large static descriptor and bool globals under `-Werror`.
- Probe signal: descriptor sizes `328` and `438` should bind only when the original Secondary Tip Switch byte is present and the HID name matches the supported models.
- Runtime signal: physical third-button events should appear as the inserted button usage without toggling eraser mode.
- Regression signal: real eraser use after out-of-proximity should still pass through unchanged.
