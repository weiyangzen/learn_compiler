# Research: sources/linux/drivers/crypto/ccree/cc_driver.h

## Purpose
This header is the central shared driver contract for the ccree stack. It defines hardware revision enums, interrupt and register helper macros, the main `struct cc_drvdata` state container, algorithm-wrapper types, and a set of small inline helpers used across the driver.

## Important APIs/Data Structures
- Module constants and bit helpers such as `DRV_MODULE_VERSION`, `CC_AXI_IRQ_MASK`, `CC_GPR0_IRQ_MASK`, `MAX_REQUEST_QUEUE_SIZE`, and `MAX_MLLI_BUFF_SIZE`.
- `enum cc_hw_rev` and `enum cc_std_body`: hardware revision and standards-body gating used during algorithm registration.
- `struct cc_cpp_req` and `struct cc_crypto_req`: request-manager-facing wrappers for completion callback and CPP protected-key metadata.
- `struct cc_drvdata`: the core per-device state containing MMIO base, IRQ snapshot, MLLI resources, algorithm lists, subsystem handles, debugfs directory, clock, revision metadata, cache/ACE register images, and security/coherency flags.
- `struct cc_crypto_alg` and `struct cc_alg_template`: wrappers around `skcipher_alg` and `aead_alg` plus ccree-specific mode metadata.
- `struct async_gen_req_ctx`: generic per-request IV DMA state and direction.
- Inline helpers: `drvdata_to_dev()`, `cc_iowrite()`, `cc_ioread()`, `cc_gfp_flags()`, and `set_queue_last_ind()`.

## Control Flow
- This header does not execute major logic, but it defines the state passed through probe, request submission, completion, algorithm registration, and teardown.
- `struct cc_alg_template` is filled by `cc_cipher.c` and `cc_aead.c`, then converted into registered algorithms.
- `struct cc_crypto_req` is the bridge between request builders and the request manager’s callback model.

## Dependencies
- Includes Linux crypto, DMA, clock, platform, and internal skcipher/aead headers.
- Includes `cc_crypto_ctx.h`, register definitions, queue definitions, and SRAM interfaces, making it the aggregation point for most low-level driver vocabulary.

## Integration Points
- Nearly every listed source file includes this header directly or indirectly.
- The hardware-interrupt masks and register-offset macros here are consumed by `cc_driver.c`, `cc_debugfs.c`, and `cc_fips.c`.
- The request and algorithm wrapper structs are shared between driver core and per-algorithm implementations.

## Risks
- `struct cc_drvdata` is a wide shared state object; field changes can ripple across probe, ISR, request mapping, debugfs, and FIPS code.
- Several macros encode hardware register semantics directly. Incorrect edits can silently alter interrupt masking or DMA behavior.
- `set_queue_last_ind()` is revision-sensitive; misusing it would affect completion signaling on newer hardware.

## Test/Build Signals
- Build signal: because this header aggregates shared types, inconsistencies surface quickly as compile failures across multiple units.
- Runtime signal: values such as `comp_mask`, `coherent`, and `sec_disabled` become visible in logs, debugfs, and request behavior.

