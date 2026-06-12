# Research: sources/linux/drivers/hid/hid-u2fzero.c

## Purpose
Adds LED "wink" and hardware RNG support for U2F Zero and Nitrokey U2F devices over their HID transport while preserving hidraw access.

## Important APIs/Data Structures
- `enum hw_revision` and `hw_configs[]`: select per-device RNG and wink command bytes.
- `struct u2f_hid_msg` and `struct u2f_hid_report`: packed U2F HID request/response framing.
- `struct u2fzero_device`: per-device HID, URB, LED, hwrng, buffers, mutex, presence flag, and revision state.
- `u2fzero_send()` and `u2fzero_recv()`: serialized output-report send and request/interrupt-URB receive paths.
- `u2fzero_init_led()` and `u2fzero_init_hwrng()`: register kernel LED and hwrng devices.

## Control Flow
`u2fzero_probe()` allocates managed buffers and state, parses the HID descriptor, starts HID with hidraw, fills an interrupt IN URB from usbhid internals, marks the device present, and registers LED and hwrng devices named from the hidraw minor. LED brightness writes trigger `u2fzero_blink()`, which sends a broadcast command. RNG reads send the revision-specific RNG command, wait for the interrupt URB completion with timeout, validate the response header length, and copy safe payload bytes to the caller. Remove clears `present`, stops HID, poisons and frees the URB.

## Dependencies
- HID and hidraw core, plus usbhid internals from `usbhid/usbhid.h`.
- USB interrupt URBs and completions.
- LED class and hwrng subsystems.
- Mutex serialization for the shared input/output buffers and URB.

## Integration Points
- Matches Cygnal U2F Zero and Clay Logic Nitrokey U2F IDs with `driver_data` selecting command bytes.
- Keeps `HID_CONNECT_HIDRAW` so user-space U2F access remains available.
- Exposes kernel-visible LED and RNG devices in addition to the normal HID node.

## Risks
- `u2fzero_fill_in_urb()` return is ignored in probe; if URB setup fails, later RNG reads may dereference an uninitialized URB.
- The receive path copies `actual_length` bytes into `struct u2f_hid_msg resp`; correctness depends on the URB length being bounded to `HID_REPORT_SIZE`.
- The implementation uses broadcast/CID-less U2F messages only and does not implement multi-packet U2F HID transactions.
- Device removal must coordinate with blocking hwrng reads; `present`, mutex locking, and URB poisoning are the key safeguards.

## Test/Build Signals
- Build requires HID, HIDRAW, LEDS, HWRNG, USB, and usbhid symbols.
- Runtime signals include LED/RNG initialization log messages and HID errors for URB/output failures.
- Functional testing should read from the registered hwrng and trigger the LED class device while hidraw U2F access still works.
