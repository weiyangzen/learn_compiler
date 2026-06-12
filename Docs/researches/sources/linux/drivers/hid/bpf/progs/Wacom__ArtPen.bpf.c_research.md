# Research: sources/linux/drivers/hid/bpf/progs/Wacom__ArtPen.bpf.c

## Purpose

This HID-BPF program smooths pressure reports for the Wacom Art Pen on supported Wacom tablets. It detects reports for the Art Pen tool type and interpolates every other pressure sample with the previous pressure value while the tip is down.

## Important APIs/Data Structures

- `HID_BPF_CONFIG` binds USB Wacom VID `0x056a` and Intuos Pro 2 M PID `0x0357`.
- `ART_PEN_ID` identifies the Art Pen tool type value.
- `struct wacom_params` stores device PID, descriptor length, report ID, and byte offsets for tip switch, pressure, and tool type.
- `devices[]` lists supported parameter sets; `params` is populated during `probe()`.
- `PEN_REPORT_LEN` is `64`.
- State variables `odd` and `prev_pressure` drive interpolation cadence.
- Inline helpers `get_bits()`, `get_u16()`, and `get_u8()` convert offsets into typed pointers inside the report buffer.

## Control Flow

- `probe()` allocates a HID context to read the actual product ID, then finds a matching `devices[]` entry by product ID and report descriptor length.
- On match, it copies that device's parameters into global `params` and returns success.
- `artpen_pressure_interpolate()` fetches a 64-byte pen report, verifies report ID and offset bounds, then checks the tool type equals `ART_PEN_ID`.
- If the tip is up, it resets `prev_pressure` to zero and restarts the odd/even cadence.
- If the tip is down and `odd` is true, it replaces pressure with the average of current and previous pressure.
- The current pressure is saved and `odd` toggles for the next report.

## Dependencies

- HID-BPF helper APIs, including context allocation/release during probe.
- Stable Wacom report layouts captured in `devices[]`.
- Correct endian and alignment behavior for reading 16-bit fields from the HID report buffer.
- Linux Wacom HID stack continues to parse the report after this event mutation.

## Integration Points

- Hooks only the HID device event path; it does not alter descriptors.
- Applies selectively to Art Pen reports, leaving other tools on the same tablet unchanged.
- Uses probe-time device parameters so the event path can be generic across supported descriptors.

## Risks

- Global `params`, `odd`, and `prev_pressure` are shared program state; multiple matching devices or tools could interact if not isolated by HID-BPF instance semantics.
- Direct `__u16 *` access into report bytes assumes offsets are valid and compatible with BPF verifier alignment rules.
- Interpolation intentionally modifies pressure latency/shape and may not suit all art workflows.
- Unsupported Wacom products require adding a new parameter entry.

## Test/Build Signals

- Build signal: BPF compilation should accept typed pointer helpers and global struct assignment.
- Probe signal: supported PID and descriptor length combinations should return success; nonmatching devices should return `-EINVAL`.
- Runtime signal: Art Pen pressure should alternate between raw and averaged values while contact is active.
- Regression signal: non-Art Pen tools and tip-up reports should pass through without pressure modification.
