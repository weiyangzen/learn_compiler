# Research: sources/linux/drivers/media/radio/radio-raremono.c

## Purpose
`radio-raremono.c` supports Thanko's Raremono, a Japanese Si4734-based USB AM/FM/SW receiver. It exposes tuning and signal status through V4L2, but only the limited firmware-supported feature set is available.

## Important APIs/Data Structures
`struct raremono_device` holds USB/V4L2/video state, mutex, a 64-byte buffer, current band, and current frequency. `bands[]` defines FM, AM, and shortwave V4L2 frequency bands. `raremono_cmd_main()` is the primary hardware command helper; it formats a HID class `SET_REPORT` based on band and frequency.

## Control Flow
Probe allocates state, then disambiguates the device from Si470x reference hardware because both share USB IDs. It sends a HID `GET_REPORT`; if the returned low 12 bits match the Si470x ID, this driver declines the device. Otherwise it registers V4L2, sets up the video device, tunes default FM 95.160 MHz, and registers `/dev/radioX`. Frequency setting chooses AM/FM/SW by range midpoint and clamps to the selected band. Tuner query reads signal strength with a HID control request.

## Dependencies
The file depends on USB HID class control messages, V4L2 ioctl/device APIs, mutexes, and unaligned big-endian helpers. It matches `10c4:818a` HID-class USB devices but self-filters in probe.

## Integration Points
It integrates with USB core as `radio-raremono` and with userspace as a V4L2 radio node supporting frequency bands. It deliberately cooperates with the Si470x USB driver by rejecting real Si470x hardware.

## Risks
Device identification relies on observed report values. The firmware hides many Si4734 capabilities, so V4L2 behavior is intentionally narrow. There are no controls, no RDS, no hardware seek, and minimal power management.

## Test/Build Signals
Build requires USB and V4L2. Runtime signs are correct rejection of Si470x devices with the same IDs, successful Raremono registration, valid band enumeration, tuning across AM/FM/SW, and signal values from the status report.
