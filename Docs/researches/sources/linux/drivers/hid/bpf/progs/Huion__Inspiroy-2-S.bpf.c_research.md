# Research: sources/linux/drivers/hid/bpf/progs/Huion__Inspiroy-2-S.bpf.c

## Purpose

This HID-BPF program fixes the Huion Inspiroy 2 S tablet across both factory firmware mode and vendor/raw tablet mode. It replaces broken or unhelpful report descriptors, optionally disables duplicate firmware-mode pen/pad nodes when a matching `HUION_FIRMWARE_ID` udev property proves the device is in switched mode, and translates vendor reports into normal pen and tablet-pad reports.

## Important APIs/Data Structures

- `HID_BPF_CONFIG` binds the program to USB Huion VID `0x256c`, PID `0x0066`.
- `UDEV_PROP_HUION_FIRMWARE_ID` and `EXPECTED_FIRMWARE_ID` gate whether firmware-mode pen/pad descriptors are disabled.
- Descriptor constants distinguish the original pad, pen, and vendor report descriptors and their report IDs/lengths.
- `fixed_rdesc_pad`, `fixed_rdesc_pen`, and `fixed_rdesc_vendor` are replacement HID report descriptors; `disabled_rdesc_pen` and `disabled_rdesc_pad` hide inactive duplicate nodes as vendor collections.
- Global state `last_button_state`, `last_tip_state`, `last_sec_barrel_state`, and `force_tip_down_count` smooths raw pad and stylus state transitions across events.

## Control Flow

- `hid_fix_rdesc()` obtains descriptor bytes with `hid_bpf_get_data()`, checks `hctx->size`, and copies the matching fixed or disabled descriptor into place.
- Firmware-mode pad reports with `PAD_REPORT_ID` are decoded from keyboard shortcut bytes into a compact pad report carrying one button index and a relative wheel value.
- Vendor/raw reports with `VENDOR_REPORT_ID` are split by flag bits: pad reports become `PAD_REPORT_ID` reports, while pen reports mostly pass through with correction for transient tip-up glitches during secondary barrel changes.
- The tip glitch workaround forces `Tip Switch` back down for a few reports when the secondary barrel button changes while the tip was previously down.
- `probe()` only accepts the three known descriptor sizes, and `HID_BPF_OPS(inspiroy_2)` wires both descriptor and event hooks.

## Dependencies

- Kernel HID-BPF helpers from `hid_bpf.h`, `hid_bpf_helpers.h`, and `hid_report_helpers.h`.
- HID report descriptor construction macros such as `UsagePage_Digitizers`, `CollectionApplication`, `Input`, and `FixedSizeVendorReport`.
- BPF compiler support for globals, packed structs, and builtins like `__builtin_memcpy()` and `__builtin_memcmp()`.
- Userspace/udev cooperation is optional but improves node suppression through `HUION_FIRMWARE_ID`.

## Integration Points

- Integrates with the HID-BPF loader via `HID_BPF_CONFIG`, `HID_BPF_OPS`, and the `SEC("syscall")` probe entry point.
- Produces Linux-recognizable tablet pad, pen, wheel, pressure, and button usages from either firmware keyboard reports or raw vendor reports.
- Works with external mode-switching tools such as huion-switcher or DIGImend tools by accepting both switched and unswitched descriptor layouts.
- Relies on descriptor size as the interface discriminator because the device exposes several hidraw nodes.

## Risks

- Descriptor-size matching is precise; firmware revisions that change sizes can bypass the fix or disable the wrong node.
- The event hook requests 10 bytes even though vendor reports are longer in the descriptor constants, so future changes must preserve the current access pattern or increase the requested size before reading additional bytes.
- Global state assumes a single device instance per program state; concurrent identical devices may require scrutiny depending on HID-BPF attachment semantics.
- The forced tip-down heuristic deliberately masks up to four reports and could hide a real release in unusual stylus timing sequences.

## Test/Build Signals

- Build signal: `make` in `drivers/hid/bpf/progs` should compile this `.bpf.c` with `-Werror` and strip the resulting `.bpf.o`.
- Probe signal: only descriptor sizes `65`, `93`, and `18` should return success.
- Runtime signal: in firmware mode, pad keyboard shortcuts should appear as pad buttons/wheel instead of keyboard keys; in raw mode, vendor reports should expose a usable pad and stylus.
- Regression signal: stylus secondary barrel presses during contact should not generate spurious tip releases.
