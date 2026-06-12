# Research: sources/linux/drivers/crypto/ccree/cc_driver.c

## Purpose
This file is the top-level platform driver for the ARM CryptoCell REE device. It identifies hardware revisions, maps registers, configures runtime PM and clocks, installs the ISR, initializes all crypto submodules, and tears the stack down on removal or probe failure.

## Important APIs/Data Structures
- Module parameters: `cc_dump_desc`, `cc_dump_bytes`, and `cc_sec_disable`.
- `struct cc_hw_data`: match-table metadata for each supported hardware variant.
- Static hardware descriptors for 630P, 710, 712, 713, and 703/OSCCA mode.
- `init_cc_cache_params()`: computes AXI cacheability and ACE domain register images based on hardware revision and DMA coherency.
- `cc_isr()`: central interrupt handler for completion, TEE FIPS, and AXI error events.
- `init_cc_regs()` / `fini_cc_regs()`: interrupt-mask and register initialization/teardown.
- `init_cc_resources()` / `cleanup_cc_resources()`: full probe/remove resource lifecycle.
- `cc_get_default_hash_len()`: revision-dependent helper used by AEAD code.

## Control Flow
- Module init creates the global debugfs root and registers the `platform_driver`.
- Probe enters `init_cc_resources()`:
  - Allocate and attach `struct cc_drvdata`.
  - Resolve match-table hardware metadata and register offsets.
  - Obtain clock, IO resources, IRQ, DMA mask, and runtime-PM state.
  - Wait for reset completion and verify hardware identity through signature or PIDR/CIDR registers.
  - For newer hardware, inspect engine-configuration pins and security-disable state, extending the completion interrupt mask with CPP abort bits when secure features are active.
  - Register the IRQ, compute cache/ACE parameters, initialize registers, then initialize debugfs, FIPS, SRAM manager, request manager, buffer manager, hash, cipher, and finally AEAD support.
  - On success, notify the TEE that REE FIPS status is good and drop the runtime-PM reference.
- The ISR masks completion or FIPS interrupts before deferring work, clears interrupt sources up front, records the raw IRQ bits in `drvdata->irq`, and logs AXI errors.
- Removal and failure paths unwind in reverse order through `cleanup_cc_resources()` or the `goto` ladder in probe.
- Module exit unregisters the platform driver and removes the global debugfs root.

## Dependencies
- Includes and coordinates nearly every ccree subsystem listed here: `cc_buffer_mgr.h`, `cc_debugfs.h`, `cc_cipher.h`, `cc_aead.h`, and `cc_fips.h`.
- Also depends on non-listed helpers such as request manager, hash manager, SRAM manager, PM hooks, and register-definition headers.
- Uses Linux platform, PM, clock, IRQ, and module infrastructure extensively.

## Integration Points
- Exposes the device-tree compatibles for each supported CryptoCell variant through `arm_ccree_dev_of_match`.
- Owns `struct cc_drvdata`, which all subordinate subsystems consume.
- Controls the ordering constraints among subsystems, notably hash before AEAD because AEAD depends on hash/request-manager infrastructure.
- Provides `cc_get_default_hash_len()`, `cc_wait_for_reset_completion()`, and the debug dump helper used elsewhere.

## Risks
- Probe ordering is complex and security relevant. Misordered initialization could leave interrupts unmasked, DMA resources uninitialized, or FIPS signaling incorrect.
- The ISR and FIPS tasklet rely on `drvdata->irq` as shared state. Incorrect mask handling would break completion or error recovery.
- Hardware-identification and pin-configuration checks are strict; any future hardware variant requires careful extension of revision tables and register expectations.
- The error-unwind ladder is dense. Missing a cleanup step would leak runtime-PM references, clocks, IRQ-visible state, or registered algorithms.

## Test/Build Signals
- Build signal: module metadata, OF match table, and platform-driver registration define clear probe/remove entry points.
- Runtime signal: probe logs hardware version, driver version, and security-disabled state; removal logs device termination.
- Failure signal: probe emits targeted errors for clock, DMA mask, signature/PIDR/CIDR mismatch, init-stage failures, and IRQ registration.
- Observability signal: `dump_desc`/`dump_bytes` parameters and debugfs integration provide extra operator diagnostics.

