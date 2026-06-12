# Research: sources/linux/drivers/nvmem/stm32-bsec-optee-ta.c

## Purpose
Implements the OP-TEE client side of the STM32MP BSEC PTA protocol used by the STM32 ROMEM NVMEM driver.

## Important APIs/data structures
Exports `stm32_bsec_optee_ta_open()`, `close()`, `read()`, and `write()`. Internal helpers match OP-TEE GP contexts and open/close sessions to a fixed BSEC TA UUID. PTA commands are `PTA_BSEC_READ_MEM` and `PTA_BSEC_WRITE_MEM` with shadow/fuse/lock access selectors.

## Control flow
Open finds a suitable OP-TEE context, opens a session to verify TA presence, closes that session, and returns the context. Reads open a session per call, align offset/length to 32-bit boundaries, allocate shared memory, invoke read, copy requested bytes from the aligned buffer, free shared memory, and close the session. Writes open a session, require aligned complete words, copy input to shared memory, invoke fuse write, and for upper OTPs invoke a second lock-access command with `LOCK_PERM` words.

## Dependencies
Depends on Linux TEE client APIs, OP-TEE capability flags, shared memory allocation, UUID helpers, and the public header consumed by `stm32-romem.c`.

## Integration points
Used when STM32 ROMEM selects the PTA path, either because a SoC requires it or OP-TEE is present and usable.

## Risks
TEE errors are converted to `-EIO` when the transport call succeeds but TA return code fails. Writes are irreversible and lock upper OTPs. The alignment failure path in write occurs after opening a session and returns without the common close label, which is worth auditing.

## Test/build signals
Runtime logs include context/session open failures, TA invoke failures, shared-memory mapping failures, and debug messages for write/lock OTP ranges.
