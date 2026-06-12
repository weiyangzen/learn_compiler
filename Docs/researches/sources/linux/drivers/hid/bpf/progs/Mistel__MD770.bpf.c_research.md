# Research: sources/linux/drivers/hid/bpf/progs/Mistel__MD770.bpf.c

## Purpose

This HID-BPF program fixes the second interface of the Mistel MD770 keyboard so NKRO reports beyond the first six simultaneous key presses are usable. The original descriptor declares the extended keyboard bitmap input as an array, causing malformed or ignored events; the fix changes it to variable input.

## Important APIs/Data Structures

- `HID_BPF_CONFIG` binds USB Holtek VID `0x04d9`, PID `0x0339`.
- `RDESC_SIZE` is the expected `203` byte descriptor length.
- `hid_rdesc_fixup_mistel_md770()` mutates descriptor byte `201` from `0x00` to `0x02`.
- `HID_BPF_OPS(mistel_md770)` registers only a report descriptor fixup hook.

## Control Flow

- `probe()` accepts only the `203` byte descriptor.
- The descriptor fixup gets the descriptor through `hid_bpf_get_data()`.
- If byte `201` still encodes `Input (Data,Arr,Abs)`, it changes the input attribute byte to `Input (Data,Var,Abs)`.
- The report descriptor length does not change and no runtime event rewriting occurs.

## Dependencies

- HID-BPF helpers and BPF tracing support.
- Stable descriptor layout for the MD770's second interface.
- Linux HID keyboard parser behavior for bitmap-style variable inputs.

## Integration Points

- Runs before HID parsing so the second keyboard interface registers its NKRO bitmap correctly.
- Complements the first interface, which reports the first six simultaneous keys and is not altered here.
- Exposes existing hardware reports rather than synthesizing new events.

## Risks

- Offset-only mutation can miss or misapply if firmware changes the descriptor but keeps the same size.
- The program does not inspect VID/PID in `probe()` beyond `HID_BPF_CONFIG`; descriptor-size collision is mitigated by binding metadata.
- Any future descriptor that is already fixed at byte `201` will simply be left unchanged by the conditional.

## Test/Build Signals

- Build signal: BPF compilation succeeds with local constants and no event section.
- Probe signal: only descriptor size `203` should attach.
- Runtime signal: pressing more than six non-modifier keys should produce recognized events from the second interface.
- Regression signal: byte `201` should be `0x02` after fixup when originally `0x00`.
