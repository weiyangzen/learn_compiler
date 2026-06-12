# Research: sources/linux/drivers/nvmem/lan9662-otpc.c

## Purpose
This file implements a Microchip LAN9662 OTP controller NVMEM provider with byte-level read and write support.

## Important APIs/data structures
`struct lan9662_otp` stores device and MMIO base. Register macros describe power, address, program/read data, command, pass/fail, and status registers. The provider config `otp_config` exposes 8192 bytes, byte stride/word size, and read/write callbacks.

## Control flow
Probe maps the controller registers, stores private data in the static config, and registers NVMEM. Reads power up the OTP controller, read bytes one at a time by setting address, issuing read command, waiting for go/busy flags to clear, checking read-prohibited status, and copying data, then power down. Writes power up, skip zero bytes, read current data, OR in requested bits, skip unchanged bytes, program changed bytes, check write-prohibited/fail bits, and power down.

## Dependencies
The driver depends on platform/OF matching, MMIO, iopoll helpers, module infrastructure, and NVMEM provider APIs.

## Integration points
It binds to `microchip,lan9662-otpc` and registers an NVMEM provider named `lan9662-otp`. Consumers use regular NVMEM APIs; writes follow OTP semantics by only programming additional one bits.

## Risks
OTP programming is irreversible. The code does not check the return value of `lan9662_otp_power(otp, true)` in read/write paths before proceeding. Static config mutation can be problematic for multiple instances. Byte-at-a-time access is simple but slow for large sysfs reads.

## Test/build signals
Build signals require `CONFIG_NVMEM_LAN9662_OTPC`. Runtime signals include probe registration, read timeout/status behavior, write-prohibited and fail-bit error propagation, and verification that writes only transition bits by OR-ing with existing data.
