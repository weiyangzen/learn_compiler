# Research: sources/linux/drivers/sbus/char/oradax.c

## Purpose
Implements the Oracle Data Analytics Accelerator character driver, providing a transport from user-space DAX libraries to SPARC hypervisor CCB submit, info, and kill operations.

## Important APIs/Data Structures
Important CCB-related structures are `struct dax_header`, `struct dax_control`, `struct dax_data_access`, `struct dax_ccb`, `struct dax_cca`, and per-open `struct dax_ctx`. File operations are `dax_open`, `dax_read`, `dax_write`, `dax_devmap`, and `dax_close`. Hypervisor helper paths include `dax_ccb_exec`, `dax_ccb_info`, `dax_ccb_kill`, `dax_preprocess_usr_ccbs`, `dax_lock_pages`, and `dax_unlock_pages`. Module init/exit are `dax_attach` and `dax_detach`.

## Control Flow
Attach scans the machine description for a DAX virtual device, identifies DAX1 or DAX2 compatibility, registers the matching hypervisor API version, validates the coprocessor queue size, allocates a char-device number, class, device, and cdev. Open allocates a per-thread context, a CCB buffer, and a completion area. Mmap maps the completion area read-only. Writes either submit an array of CCBs or issue immediate CCB kill/info/dequeue commands. CCB execution copies user CCBs, validates opcodes and address types, sets real completion addresses, pins user pages for VA streams, submits to the hypervisor, records result status, and unlocks unaccepted pages. Read returns the pending result for operations that need a follow-up read.

## Dependencies
Depends on SPARC hypervisor DAX calls, machine description APIs, `asm/oradax.h` ABI definitions, char-device/class infrastructure, page pinning, user-copy helpers, and physical-address conversion for kernel buffers.

## Integration Points
The user-visible device is created as `dax1` or `dax2` depending on machine-description compatibility. User-space DAX libraries mmap the completion area, write CCB arrays or commands, and read `union ccb_result` when required. The driver translates user virtual-address CCBs into alternate-context submissions for the hypervisor.

## Risks
The ABI is thread-owner sensitive: most operations require the opening thread, and `ctx->client` serializes readback state. Pinned pages must be unlocked on dequeue, close, timeout, or rejected submissions. The kernel must reject user-provided real address types before hypervisor submission. Timeout handling kills long-running CCBs after fixed polling retries. Partial acceptance leaves resubmission ordering to user space.

## Test/Build Signals
Build with `CONFIG_ORACLE_DAX` on SPARC64. Runtime tests should cover machine-description detection for DAX1/DAX2, hypervisor API registration, open/close allocation cleanup, read-only mmap length enforcement, valid and invalid CCB submission, page-pin failure reporting, kill/info/dequeue commands, partial acceptance, and timeout kill behavior.
