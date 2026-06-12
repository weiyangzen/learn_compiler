# Research: sources/linux/drivers/nvmem/stm32-bsec-optee-ta.h

## Purpose
Declares the STM32 BSEC OP-TEE PTA interface for the ROMEM driver and provides `-EOPNOTSUPP` stubs when the PTA client is disabled.

## Important APIs/data structures
The public API includes open/close plus read/write functions taking a `struct tee_context`, NVMEM offsets, buffers, byte counts, and the lower OTP boundary for write locking decisions.

## Control flow
When `CONFIG_NVMEM_STM32_BSEC_OPTEE_TA` is enabled, callers link to the implementation. Otherwise inline stubs make PTA probing fail cleanly without conditional call-site code.

## Dependencies
Depends on the TEE context type and Kconfig symbol guarding the implementation.

## Integration points
`stm32-romem.c` includes this header to attempt PTA access and to register a devm close action for the returned context.

## Risks
Disabled PTA support makes SoCs requiring TA access fail probe with `-EOPNOTSUPP`. The header does not itself include TEE declarations, so inclusion order or visible type declarations matter at call sites.

## Test/build signals
Build signals are unresolved declarations if TEE types are unavailable, or clean stubbed behavior when the Kconfig symbol is off.
