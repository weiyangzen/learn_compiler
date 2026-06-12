# Research: sources/linux/drivers/hid/bpf/progs/Rapoo__M50-Plus-Silent.bpf.c

## Purpose

This HID-BPF program enables the side buttons on the Rapoo M50 Plus Silent mouse. The original descriptor reports five button bits but sets `Usage Maximum` to `3`, preventing buttons four and five from being mapped; the fix raises that usage maximum to `5`.

## Important APIs/Data Structures

- `HID_BPF_CONFIG` binds USB Rapoo VID `0x24ae`, PID `0x2015`.
- `RDESC_SIZE` is the expected `186` byte descriptor length.
- `hid_rdesc_fixup_rapoo_m50()` mutates descriptor byte `17` from usage maximum `3` to `5`.
- `HID_BPF_OPS(rapoo_m50)` registers only descriptor fixup behavior.

## Control Flow

- `probe()` allows only descriptor size `186`.
- The fixup fetches the descriptor with `hid_bpf_get_data()`.
- If byte `17` still equals `0x03`, it is changed to `0x05`.
- No report size, report count, or event payload changes are required.

## Dependencies

- HID-BPF helper APIs and BPF tracing macros.
- Stable mouse descriptor layout placing the button usage maximum at offset `17`.
- Linux HID input mapping that exposes side buttons once the usage range covers five buttons.

## Integration Points

- Runs before HID input device creation, so the mouse appears with five mapped buttons.
- Leaves consumer-control, system-control, and vendor-defined descriptor sections untouched.
- Requires no userspace cooperation; existing side-button report bits become visible.

## Risks

- If a same-size descriptor changes offset `17`, the patch may be skipped or could modify the wrong item.
- The fix assumes the device already sends valid data for five button bits, as implied by report count `5`.
- Future kernel quirks could make this HID-BPF fix redundant; the current probe only gates by descriptor size.

## Test/Build Signals

- Build signal: BPF object generation should pass for the simple descriptor fixup.
- Probe signal: descriptor size `186` should attach.
- Runtime signal: the two side buttons should appear as button 4 and button 5 in input-event tools.
- Regression signal: left, right, middle, wheel, and other descriptor sections should remain unchanged.
