# Research: sources/linux/drivers/nvme/host/fault_inject.c

## Purpose

`fault_inject.c` provides NVMe host fault injection support. It creates per-controller or per-namespace debugfs fault-injection controls and, when configured to fail a request, writes an NVMe status code into the request so higher-level completion logic observes an injected controller-style failure.

## Important APIs and Data Structures

The file uses `struct nvme_fault_inject`, which is defined in `nvme.h` and contains a `struct fault_attr`, debugfs parent dentry, injected status code, and `dont_retry` flag. It also uses `struct request`, `struct gendisk`, `struct nvme_ns`, and `struct nvme_request`.

Public functions are `nvme_fault_inject_init()`, `nvme_fault_inject_fini()`, and exported `nvme_should_fail()`. The module parameter `nvme_core.fail_request=<interval>,<probability>,<space>,<times>` seeds a static default fault attribute through `setup_fault_attr()`.

## Control Flow

Initialization starts in `nvme_fault_inject_init()`. If the boot/module parameter is present, it parses the parameter into the global default `fault_attr`. It creates a debugfs directory named after the controller or disk, copies the default fault attributes into the per-object fault injection state, creates a `fault_inject` debugfs attribute directory, then initializes writable controls for `status` and `dont_retry`. The default injected status is `NVME_SC_INVALID_OPCODE`, and `dont_retry` defaults to true.

Finalization is simple: `nvme_fault_inject_fini()` recursively removes the debugfs tree stored in the fault injection state.

At request time, `nvme_should_fail()` chooses the fault-injection object. If the request queue has a disk, it treats the request as namespace I/O and uses `disk->private_data` to find the namespace fault injector. If no disk is present, it uses the controller-level fault injector through `nvme_req(req)->ctrl`. If `should_fail()` says to inject, it copies the configured status code and optionally ORs in `NVME_STATUS_DNR` when `dont_retry` is true, then stores that status in `nvme_req(req)->status`.

## Dependencies

This file depends on Linux fault-injection infrastructure, debugfs, module parameters, and NVMe host structures from `nvme.h`. It is initialized and finalized by `core.c` for controllers in `nvme_add_ctrl()`/`nvme_uninit_ctrl()` and for namespaces in `nvme_alloc_ns()`/`nvme_ns_remove()`.

The request completion path in `core.c` interprets the injected status through normal NVMe retry, DNR, failover, logging, and block-status conversion logic. The file does not complete requests itself; it only modifies the request status when invoked by transport/request paths.

## Integration Points

Users can configure defaults at module load with `nvme_core.fail_request` and tune active objects through debugfs. Per-controller fault injection affects admin/no-disk requests, while per-namespace fault injection affects block I/O requests associated with a disk.

Transport or queue code must call `nvme_should_fail()` at the appropriate point for injection to take effect. The exported symbol allows other NVMe host code to use the same status injection path without duplicating debugfs or fault attribute handling.

## Risks

Debugfs creation failures are non-fatal; the code logs warnings and leaves fault injection effectively unavailable for that object. Callers must tolerate a missing `parent` dentry during finalization. The disk path assumes `disk->private_data` is an `nvme_ns`; if a disk exists but has no namespace, it emits a one-time warning and skips injection.

Injected statuses interact with retry and failover logic. Setting `dont_retry` adds DNR and should suppress retry; clearing it can exercise retry paths repeatedly depending on the configured fault attributes and `max_retries`. Because the function only mutates `nvme_req(req)->status`, caller ordering matters: later status writes could overwrite the injected failure.

## Test and Build Signals

Build signals include availability of `CONFIG_FAULT_INJECTION`/debugfs-related infrastructure through included headers and the exported `nvme_should_fail()` symbol. Runtime signals include debugfs directories named for controllers or namespace disks, `fault_inject` attributes, writable `status` and `dont_retry` controls, and the `nvme_core.fail_request` module parameter.

Validation should cover controller-level and namespace-level debugfs creation/removal, boot parameter parsing, injected default invalid-opcode status, toggling DNR through `dont_retry`, repeated/probabilistic failure settings, behavior when debugfs creation fails, and request completion behavior when injected statuses are retried or completed.
