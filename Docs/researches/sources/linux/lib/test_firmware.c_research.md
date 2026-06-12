# Research: sources/linux/lib/test_firmware.c

## Purpose
- Implements a miscdevice/sysfs test harness for the firmware loader and firmware-upload APIs. It can trigger synchronous, direct, asynchronous, custom fallback, batched, platform, and upload scenarios while exposing configuration and result state to userspace tests.

## Important APIs/Data Structures
- `struct test_config` stores firmware name, batching options, into-buffer options, uevent behavior, request count, read index, upload name, result, and the selected request function.
- `struct test_batched_req` tracks each sync or async batched firmware request, completion, task, firmware pointer, and copied buffer.
- `struct test_firmware_upload` stores registered upload devices, staging buffer, cancel flag, injected error, and `struct fw_upload` handle.
- Sysfs attributes include `config*`, `trigger_request`, `trigger_async_request`, `trigger_custom_fallback`, `trigger_batched_requests`, `trigger_batched_requests_async`, `upload_register`, `upload_unregister`, `upload_read`, `read_firmware`, `test_result`, and `release_all_firmware`.
- `upload_test_ops` implements firmware upload `prepare`, `write`, `poll_complete`, `cancel`, and `cleanup` callbacks.

## Control Flow
- Module init allocates default config, registers miscdevice `test_firmware`, and attaches the sysfs attribute group.
- Simple triggers release prior firmware state, request a named firmware object, and store it for reads through either the miscdevice or sysfs.
- Batched sync requests allocate request records, launch kthreads, wait for completions, and defer firmware release until userspace asks for it.
- Batched async requests submit `request_firmware_nowait()` calls, collect callbacks, and record the first setup or callback failure in `test_result`.
- Upload registration creates named firmware-upload devices; upload callbacks support size checks, partial writes in odd block sizes, cancel waiting, and error injection strings such as `inject:transferring:timeout`.

## Dependencies
- Depends on the firmware loader, miscdevice, sysfs attribute, kthread, completion, vmalloc, EFI embedded firmware, and firmware upload APIs.
- Imports namespace `TEST_FIRMWARE` for firmware test-only symbols.
- Optional platform firmware path depends on `CONFIG_EFI_EMBEDDED_FIRMWARE`.

## Integration Points
- Exposes `/dev/test_firmware` plus sysfs attributes on the miscdevice for tools such as firmware selftests.
- Integrates directly with `request_firmware*()`, `firmware_request_platform()`, and `firmware_upload_register()`.
- The batched paths model driver probe or multi-device firmware-load concurrency.

## Risks
- Most shared state is protected by `test_fw_mutex`, but callback completion and global `test_firmware` lifetime remain sensitive to trigger ordering.
- Configuration changes are rejected while batched request state exists for some fields; tests must call `release_all_firmware` before resizing batches or buffers.
- Async firmware APIs provide only a NULL firmware pointer on not-found callbacks, so the harness infers `-ENOENT`.
- Upload error strings are parsed with prefix comparisons; ambiguous names or unterminated sysfs input can affect matching behavior.

## Test/Build Signals
- Build signal is successful module compilation with firmware loader and upload support.
- Runtime pass signals include successful sysfs writes returning the input count, expected `test_result`, readable firmware bytes, and upload buffers matching submitted data.
- Failure signals include negative sysfs returns, `test_result` preserving first setup/API error, and kernel log messages from each trigger.
