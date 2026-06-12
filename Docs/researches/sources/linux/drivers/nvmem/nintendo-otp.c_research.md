# Research: sources/linux/drivers/nvmem/nintendo-otp.c

## Purpose
Exposes Nintendo Wii and Wii U OTP banks as root-only, read-only NVMEM.

## Important APIs/data structures
`struct nintendo_otp_devtype_data` supplies provider name and bank count. `nintendo_otp_reg_read()` issues big-endian read commands through `HW_OTPCMD` and reads `HW_OTPDATA`.

## Control flow
Probe matches devtype data, maps registers, configures root-only read-only NVMEM with 4-byte stride, sets size from bank count, and registers. Reads convert byte offsets into bank and word address, issue `OTP_READ | bank | addr`, and read one word at a time.

## Dependencies
Uses OF device matching, platform MMIO mapping, big-endian I/O helpers, and NVMEM provider registration.

## Integration points
Supports `nintendo,hollywood-otp` for Wii and `nintendo,latte-otp` for Wii U; the memory contains console-specific secrets, hence `root_only`.

## Risks
No explicit polling or error status is checked after issuing commands. Access is word-granular and depends on NVMEM enforcing proper size/stride.

## Test/build signals
Build registers `nintendo-otp`; runtime success is a 128-byte Wii or 1024-byte Wii U NVMEM region.
