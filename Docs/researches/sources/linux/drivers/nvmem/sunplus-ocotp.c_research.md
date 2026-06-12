# Research: sources/linux/drivers/nvmem/sunplus-ocotp.c

## Purpose
Exposes Sunplus SP7021/QAC628 OCOTP bytes as a read-only NVMEM provider.

## Important APIs/data structures
`struct sp_ocotp_priv` stores two MMIO bases (`hb_gpio` and `otprx`) plus clock. `sp_otp_read_real()` programs OTP read address/control registers and extracts the requested byte from HB GPIO data.

## Control flow
Probe maps the named MMIO resources, gets and prepares the clock, registers a byte-stride read-only NVMEM provider, and records the handle. Reads enable the clock, iterate each byte address, run the hardware read sequence, poll `OTP_READ_DONE`, fetch the byte, then disable the clock.

## Dependencies
Uses named platform resources, clock framework, bitfield helpers, iopoll, MMIO accessors, and NVMEM provider core.

## Integration points
Matches `sunplus,sp7021-ocotp`; NVMEM cells can reference byte offsets in the fixed OTP size.

## Risks
The matched `sp_ocotp_data` size is not used to override the static config. The driver prepares the clock at probe and unprepares only on registration failure, relying on device lifetime otherwise. Each byte read performs a full hardware sequence, so large reads are slow.

## Test/build signals
Runtime errors include clock/get failures, NVMEM registration failure, and `OTP read fail` with address on timeout.
