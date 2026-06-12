# Research: sources/linux/drivers/platform/x86/intel_scu_ipc.c

## Purpose
This module implements the Intel SCU IPC core for platforms where the IA core communicates with the System Controller Unit through memory-mapped IPC registers. It provides exported kernel APIs for PMIC/MSIC register access and generic SCU commands.

## Important APIs/data structures
`struct intel_scu_ipc_dev` wraps the device, owner module, mapped IPC base, completion, and registration data. Exported APIs include instance management (`intel_scu_ipc_dev_get()`, `intel_scu_ipc_dev_put()`, managed get), register access (`intel_scu_ipc_dev_ioread8()`, `iowrite8()`, `readv()`, `writev()`, `update()`), command APIs (`intel_scu_ipc_dev_simple_command()`, `intel_scu_ipc_dev_command_with_size()`), and registration APIs (`__intel_scu_ipc_register()`, `intel_scu_ipc_unregister()`, managed register).

## Control flow
Registration enforces a single global IPC device, requests and maps the MMIO region, optionally registers an IRQ handler, registers a class device, then publishes it as `ipcdev`. Calls serialize through `ipclock`, check that the IPC block is not busy, write command/data buffers, issue an IPC command, and wait either by interrupt completion or polling. Unregister clears the global pointer and unregisters the device, whose release path frees IRQ, mapping, memory region, and object.

## Dependencies
The file depends on device classes, MMIO, completions, IRQs, polling, module refcounting, devres, and `linux/platform_data/x86/intel_scu_ipc.h`.

## Integration points
PCI and platform shim drivers provide `intel_scu_ipc_data` and call the registration APIs. Other kernel drivers obtain the singleton instance or pass an explicit handle to exported accessors. The utility character driver uses the exported register access APIs.

## Risks
Only one IPC instance is supported, so duplicate providers fail with `-EBUSY`. Command buffers are limited to four u32 words in the generic command path and up to five PMIC register entries in vector access paths. IRQ-less operation falls back to polling, making timeout behavior platform-dependent. Module ownership is protected for consumers that use `intel_scu_ipc_dev_get()`.

## Test/build signals
Build requires the platform-data header and users of exported symbols to match prototypes. Runtime signals include an `intel_scu_ipc` class device, successful provider registration from PCI/platform drivers, and command failures logged with command values.
