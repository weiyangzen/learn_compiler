# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_accel_engine.c

## Purpose
This file implements AE firmware lifecycle management. It initializes the HAL-backed firmware loader, requests MMP and UOF firmware blobs, optionally loads multiple service-specific UOF objects, starts and stops AEs, and tears everything down on error or shutdown.

## Important APIs/Data Structures
Important APIs are `adf_ae_init()`, `adf_ae_fw_load()`, `adf_ae_fw_load_images()`, `adf_ae_start()`, `adf_ae_stop()`, `adf_ae_fw_release()`, and `adf_ae_shutdown()`. The important data structure is `adf_fw_loader_data`, which wraps the HAL loader handle and loaded firmware blobs.

## Control Flow
Bring-up flow is `adf_ae_init()` -> HAL init/reset -> `adf_ae_fw_load()` -> optional multi-object load via family UOF callbacks -> `adf_ae_start()`. Shutdown runs the reverse order, with `adf_ae_stop()` and `adf_ae_fw_release()`/`adf_ae_shutdown()` cleaning up the loader state.

## Dependencies
It depends on firmware-loading services from the kernel, the HAL/UOF helper APIs, and family-provided hw-data callbacks for firmware names, object counts, object names, and AE masks.

## Integration Points
It is the generic execution engine behind family-specific firmware metadata. Family hw-data tells it what to load; this file performs the actual load/start/stop work.

## Risks
The biggest risks are bad family-provided UOF metadata and partial-load failures. Those surface here as mapping or load errors and can leave bring-up blocked very early in the lifecycle.

## Test/Build Signals
Signals are firmware request/load errors, AE start/stop logs, and successful use of family UOF callbacks. There are no self-tests.
