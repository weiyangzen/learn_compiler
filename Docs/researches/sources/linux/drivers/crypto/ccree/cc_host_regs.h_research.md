# Research: sources/linux/drivers/crypto/ccree/cc_host_regs.h

## Purpose
This header is a register-definition map for the CryptoCell host-facing block. It exposes offsets and bitfield positions for interrupt status/mask/clear registers, boot capability discovery, power-down control, SRAM threshold discovery, and identification/version registers.

## Important APIs/Data Structures
- Register offsets such as `CC_HOST_IRR_REG_OFFSET`, `CC_HOST_IMR_REG_OFFSET`, `CC_HOST_ICR_REG_OFFSET`, `CC_HOST_POWER_DOWN_EN_REG_OFFSET`, and `CC_HOST_SEP_SRAM_THRESHOLD_REG_OFFSET`.
- Interrupt bit definitions used by the request manager for completion and abort handling:
  - `CC_HOST_IRR_DSCRPTR_COMPLETION_LOW_INT_BIT_SHIFT`
  - `CC_HOST_IRR_AXI_ERR_INT_BIT_SHIFT`
  - AES/SM abort slot bits used for CPP completion/error decoding.
- Capability/identity fields:
  - `CC_HOST_BOOT_*`
  - `CC_HOST_SIGNATURE_*`
  - `CC_HOST_VERSION_*`
- Miscellaneous state registers such as `CC_SECURITY_DISABLED`, `CC_NVM_IS_IDLE`, and `CC_HOST_GPR0`.

## Control Flow
- This file contains no executable code. Control flow is indirect: driver code reads and writes these offsets through `cc_ioread`/`cc_iowrite`, then applies the shift/size metadata to mask or decode specific bits.
- `cc_request_mgr.c` uses the interrupt-related fields to classify completion and CPP abort conditions.
- `cc_pm.c` uses the host power-down enable register during suspend/resume.
- `cc_sram_mgr.c` uses the SRAM threshold register on pre-712 hardware to choose the start of the software SRAM pool.

## Dependencies
- Pure macro header with no local code dependencies beyond the driver’s register-access helpers and any `CC_REG()` macro defined elsewhere.

## Integration Points
- Shared low-level contract for multiple ccree source files, especially request management, PM, and SRAM allocation.
- Hardware revision/probing code outside this subset likely uses the signature/version/boot fields to detect capabilities that later gate algorithm registration in `cc_hash.c`.

## Risks
- These constants must exactly match the hardware programming manual. A single bad offset or bit position can produce misrouted interrupts, broken suspend/resume, or incorrect hardware capability detection.
- The header mixes multiple hardware-generation variants, so consumers must choose the correct register for the active revision.

## Test/Build Signals
- Build signal is weak because macro headers compile even when semantically wrong.
- Runtime signals are strong: working interrupts, correct queue management, valid SRAM pool initialization on older hardware, and successful power gating all depend on these definitions.
- Capability-detection tests should confirm that revision- and feature-gated algorithms match the actual hardware.
