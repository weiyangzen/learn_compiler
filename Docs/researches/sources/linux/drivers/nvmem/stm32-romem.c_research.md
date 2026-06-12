# Research: sources/linux/drivers/nvmem/stm32-romem.c

## Purpose
Provides STM32 factory-programmed memory and BSEC OTP NVMEM access through direct MMIO, ARM SMC, or OP-TEE PTA depending on SoC and firmware availability.

## Important APIs/data structures
`struct stm32_romem_cfg` defines size, lower OTP boundary, and whether TA is required. `struct stm32_romem_priv` stores MMIO base, NVMEM config, lower boundary, and optional TEE context. Read/write callbacks cover raw ROMEM, BSEC SMC, and PTA wrapper paths.

## Control flow
Probe maps MMIO and builds common OTP NVMEM config. For simple STM32 OTP nodes without match data, it registers read-only byte reads. For BSEC nodes, it sets configured size/lower boundary, tries PTA if required or OP-TEE is present, falls back to SMC if allowed and supported, assigns read/write callbacks, and registers. BSEC reads align to 32-bit words and use lower shadow registers directly or SMC for upper words; writes require aligned full words and use SMC programming.

## Dependencies
Uses MMIO, ARM SMCCC, OF probing, OP-TEE detection, the STM32 BSEC PTA helper header, and NVMEM core.

## Integration points
Supports STM32F4 OTP and STM32MP15/13/25 BSEC compatibles. Legacy fixed cells are enabled for board-specific OTP consumers.

## Risks
OTP programming is permanent; upper ECC-protected OTPs are word-programmable only and warned about. PTA requirement means missing OP-TEE support can block probe. SMC availability is probed by reading shadow word zero.

## Test/build signals
Runtime logs include failed SMC reads/writes, PTA open/close action failures, upper OTP programming warning, and probe deferral while OP-TEE is unavailable.
