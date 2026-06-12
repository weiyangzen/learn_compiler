# Research: sources/linux/drivers/hid/bpf/progs/IOGEAR__Kaliber-MMOmentum.bpf.c

## Purpose

This HID-BPF program enables the extra buttons on the IOGEAR Kaliber Gaming MMOmentum Pro mouse. The original keyboard-interface report descriptor marks several button-related inputs as constants, so Linux only exposes five buttons; this fix changes those inputs to data fields.

## Important APIs/Data Structures

- `HID_BPF_CONFIG` binds USB VID `0x258a` and PID `0x0027`.
- `hid_fix_rdesc()` uses a local offsets array `{84, 112, 140}` for descriptor `Input` items that may need correction.
- `probe()` restricts attachment to the `213` byte keyboard interface descriptor.
- `HID_BPF_OPS(iogear_kaliber_momentum)` registers only a report descriptor fixup hook.

## Control Flow

- The fixup fetches the descriptor with `hid_bpf_get_data()`.
- It first checks `data[3] == 0x06` to avoid non-keyboard interfaces.
- For each known offset, it changes `Input (Cnst,Var,Abs)` encoded as `0x81, 0x03` into `Input (Data,Var,Abs)` encoded as `0x81, 0x02`.
- It returns `0`, modifying the descriptor in place without changing descriptor length.

## Dependencies

- HID-BPF helper APIs and `bpf_tracing.h` for program section and `BPF_PROG` support.
- Stable descriptor offsets for the keyboard interface.
- Kernel HID parser behavior that exposes buttons once descriptor fields are no longer constants.

## Integration Points

- Integrates at descriptor parse time before Linux HID creates input mappings.
- Targets only the keyboard-like interface of a multi-interface mouse, leaving other interfaces untouched.
- Produces normal input events from controls the device already sends but the original descriptor hid.

## Risks

- Offset-based mutation can affect the wrong item if a firmware descriptor has the same size but different layout.
- The VID is shared by several brands, so the PID and descriptor-size guard are important to avoid accidental attachment.
- There is no event filtering; if the device reports malformed data after descriptor exposure, the kernel will receive it directly.

## Test/Build Signals

- Build signal: this small `.bpf.c` should compile into `.bpf.o` with no warnings.
- Probe signal: only descriptor size `213` should attach.
- Runtime signal: all 12 intended mouse buttons should become visible to input tooling.
- Regression signal: descriptor bytes at the three offsets should be `0x81,0x02` after fixup when they originally were constants.
