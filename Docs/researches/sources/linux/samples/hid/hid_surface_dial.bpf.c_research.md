# Research: sources/linux/samples/hid/hid_surface_dial.bpf.c

## Purpose

HID-BPF program that morphs Microsoft Surface Dial reports into mouse-like input and configures haptic feedback through a BPF syscall program.

## Important APIs and Data Structures

Defines `hid_device_event`, `hid_rdesc_fixup`, and `SEC("syscall") set_haptic`; uses HID-BPF data/context/hardware-request kfuncs, global variables `resolution` and `physical`, and `struct hid_bpf_ops surface_dial`.

## Control Flow

Descriptor fixup rewrites hard-coded descriptor offsets to convert touch/dial/X/Y semantics and resolution fields. Device-event handling clears touch and X/Y fields. `set_haptic` allocates a HID context, gets the feature report, toggles the haptic auto-trigger byte based on resolution, sends a set-report request, stores the retval, and releases the context.

## Dependencies

Depends on HID-BPF struct_ops, syscall BPF program test-run support, feature report support on the device, and descriptor offsets matching Surface Dial firmware.

## Integration Points

Loaded and configured by `hid_surface_dial.c`, which sets the HID id and writes resolution/physical globals before attaching.

## Risks

Hard-coded report descriptor offsets are fragile; haptic feature report layout is device-specific; `haptic_data` is global BPF data and must remain within verifier constraints; wrong resolution can alter user-visible behavior.

## Test and Build Signals

Build via BPF skeleton generation. Runtime signals are successful struct_ops attach, converted wheel/button behavior, successful haptic `GET_REPORT`/`SET_REPORT`, and BPF trace output.
