# Research: sources/linux/drivers/s390/block/dasd_erp.c

## Purpose

`dasd_erp.c` provides shared DASD error recovery procedure helpers. It allocates and frees ERP channel requests from a device-local ERP memory pool, implements the default retry action and default ERP-chain postaction, and forwards sense-data logging to the active DASD discipline. The file supplies generic recovery behavior that specific disciplines such as ECKD and FBA can reuse or wrap.

## Important APIs and Data Structures

- `dasd_alloc_erp_request()` allocates a `struct dasd_ccw_req` plus optional CCW array and data area from `device->erp_chunks`, aligns the embedded data areas, initializes request lists, marks the request as ERP, converts the request magic to EBCDIC, and takes a device reference.
- `dasd_free_erp_request()` returns an ERP request to `device->erp_chunks` under `device->mem_lock` and drops the device reference count.
- `dasd_default_erp_action()` retries the current request when retries remain, refreshes the logical path mask unless the request is a path-verification request, and marks the request failed when retries are exhausted.
- `dasd_default_erp_postaction()` unwinds an ERP chain, frees all ERP requests that refer back to the original request, propagates final timestamps/start device, and sets the original request to done or failed.
- `dasd_log_sense()` prints timeout/transport errors directly and otherwise delegates human-readable sense dumps to `device->discipline->dump_sense`.
- `dasd_log_sense_dbf()` delegates debug-feature sense logging to `device->discipline->dump_sense_dbf`.
- Exported symbols make these helpers available to discipline modules.

## Control Flow

ERP allocation first asserts that the requested data and CCW areas fit within page-sized limits, computes one contiguous chunk layout for the request object, CCW array, and data area, allocates from the device ERP chunk pool under a spinlock, zeroes and initializes request metadata, sets `DASD_CQR_FLAGS_USE_ERP`, and increments the device reference.

The default action is intentionally simple. If retries remain, it logs a debug event, refreshes `cqr->lpm` from the current operational path mask unless the request itself verifies a path, and returns the same request marked `DASD_CQR_FILLED` for retry. If no retries remain, it logs an error, marks the request failed, stores `stopclk`, and returns the same request.

The postaction assumes it is called with an ERP head that refers to an original CQR. It captures whether the head completed successfully, then iterates backward through `cqr->refers`, removing ERP requests from the block queue, freeing each ERP request, and eventually reaching the original request. The original receives the saved timing/start-device data and final `DASD_CQR_DONE` or `DASD_CQR_FAILED` status.

Sense logging checks special interrupt return codes first. Timeouts and transport errors produce concise `dev_err()` output. Other errors are discipline-specific, so the file calls the discipline dump callbacks if present.

## Dependencies

The file includes kernel export, ctype/init, S390 debug and EBCDIC helpers, user-access headers, and `dasd_int.h`. It depends on DASD core definitions for `struct dasd_ccw_req`, `struct dasd_device`, request status values, flags, chunk allocation helpers, path masks, debug macros, and discipline callback slots.

It is deliberately discipline-neutral except for callback dispatch. ECKD and FBA select these functions through their `erp_action` and `erp_postaction` callbacks, while ECKD can choose a model-specific 3990 recovery action instead.

## Integration Points

- DASD disciplines call or return `dasd_default_erp_action` and `dasd_default_erp_postaction` from discipline-specific ERP selectors.
- The DASD core uses exported allocation/free helpers to create ERP requests that are chained to failed original requests through `cqr->refers`.
- Sense logging integrates with discipline-specific dumpers, so ECKD and FBA can format their own CCW/TCW and sense-data context.
- Device memory management integrates through `device->erp_chunks`, `device->mem_lock`, and `device->ref_count`.

## Risks

- The allocator uses `BUG_ON()` when requested CCW or data areas exceed one page. Callers must validate or bound sizes before invoking it in recoverable paths.
- `dasd_free_erp_request()` decrements `device->ref_count` directly instead of calling a higher-level put helper. This must remain consistent with `dasd_get_device()` in the allocator.
- Postaction assumes a well-formed ERP chain with non-null `refers` and `function`; malformed chains trip `BUG_ON()` or corrupt queue/list state.
- Default retry refreshes `lpm` from current operational paths. For path-sensitive recovery, callers must set `DASD_CQR_VERIFY_PATH` to avoid unintentionally changing path selection.
- Logging delegates through discipline function pointers. Missing dump callbacks are tolerated, but incorrect discipline callbacks can make generic recovery logs misleading.

## Test and Build Signals

- Build signals: all exported symbols should resolve for DASD discipline modules, and `dasd_int.h` status/flag definitions must match this file's expectations.
- Unit-style tests are difficult in-kernel, but allocation/free paths can be exercised by forcing recoverable I/O errors and confirming ERP chunk accounting and device references return to baseline.
- Runtime signals: retry exhaustion should emit the default ERP failure message and mark the original CQR failed after postaction; successful ERP chains should free intermediate ERP requests and complete the original CQR.
- Logging signals: timeout and transport errors should produce concise messages, while media/sense errors should invoke the active discipline's detailed dump functions.
