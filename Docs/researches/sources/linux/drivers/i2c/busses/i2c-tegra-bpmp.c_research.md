# Research: sources/linux/drivers/i2c/busses/i2c-tegra-bpmp.c

## Purpose
This driver exposes Tegra BPMP-managed I2C buses as Linux I2C adapters. Instead of programming I2C controller registers directly, it serializes Linux `struct i2c_msg` arrays into BPMP firmware IPC requests and deserializes read data from firmware responses.

## Important APIs and Data Structures
`struct tegra_bpmp_i2c` stores the adapter, device, BPMP handle, and firmware bus ID. Transfer serialization uses BPMP ABI structures `mrq_i2c_request`, `mrq_i2c_response`, and `tegra_bpmp_message`. The adapter algorithm provides `.xfer`, `.xfer_atomic`, and advertised functionality including I2C, SMBus emulation, 10-bit addresses, protocol mangling, and no-start.

Helper functions translate Linux I2C flags to `SERIALI2C_*`, serialize each message as little-endian address/flags/length plus write data, check IPC input/output buffer limits, submit `MRQ_I2C`, and copy read response data back into the original message buffers.

## Control Flow
Probe obtains the parent BPMP object, reads `nvidia,bpmp-bus-id`, initializes adapter metadata, stores driver data, and registers the adapter. `tegra_bpmp_i2c_xfer_common` validates total write and read sizes against BPMP IPC buffer limits, zeroes request/response objects, serializes the message list, performs a normal or atomic BPMP transfer, deserializes read payloads, and returns the number of messages on success.

Firmware return codes are mapped to Linux errors: arbitration loss to `-EAGAIN`, timeout to `-ETIMEDOUT`, NAK to `-ENXIO`, and otherwise `-EIO`.

## Dependencies
The driver depends on the Tegra BPMP subsystem and ABI, platform/OF, Linux I2C core, and PM/runtime headers. It matches `nvidia,tegra186-bpmp-i2c`.

## Integration Points
This adapter is a firmware transport shim. Device tree supplies the BPMP bus ID and the platform parent supplies the BPMP handle. Atomic I2C calls use `tegra_bpmp_transfer_atomic`; normal calls use `tegra_bpmp_transfer`.

## Risks
Correctness depends on BPMP firmware implementing the same serialized ABI and enforcing actual bus semantics. Length checking separates write-side serialized input from read-side output but does not include headers for read messages in the output size, matching the ABI but easy to misunderstand. Any new Linux I2C flag must be translated explicitly or it will be silently omitted by current helper behavior. The driver cannot perform local bus recovery or timing changes.

## Test and Build Signals
Build requires Tegra BPMP headers/support and I2C core. Runtime tests should cover normal and atomic transfers, mixed write/read message arrays, 10-bit and protocol-mangling flags, maximum IPC buffer boundaries, firmware NAK/timeout/arbitration-loss mapping, missing BPMP parent data, and missing `nvidia,bpmp-bus-id`.
