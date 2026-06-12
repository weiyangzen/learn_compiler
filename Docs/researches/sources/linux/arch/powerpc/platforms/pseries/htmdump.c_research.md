# Research: sources/linux/arch/powerpc/platforms/pseries/htmdump.c

## Purpose
This module exposes PowerVM Hardware Trace Macro data and control operations through debugfs. It lets privileged users configure, start, stop, inspect, and dump HTM trace, status, capability, processor, and system-memory data via the `H_HTM` hypervisor call.

## Important APIs/data structures
Key state is a set of global buffers (`htm_buf`, `htm_status_buf`, `htm_info_buf`, `htm_caps_buf`, `htm_mem_buf`) plus selector variables such as `nodeindex`, `nodalchipindex`, `coreindexonchip`, `htmtype`, `htmconfigure`, `htmstart`, `htmsetup`, and `htmflags`. `htm_return_check()` translates hypervisor return codes. Read handlers such as `htmdump_read()`, `htmstatus_read()`, `htminfo_read()`, `htmcaps_read()`, and `htmsystem_mem_read()` expose various `H_HTM_OP_*` outputs. Simple-attribute setters drive configure/start/setup/flag operations.

## Control flow
Module init rejects execution inside KVM guests, allocates the backing buffers, creates the `htmdump` debugfs directory, and publishes selector plus data/control files. Data reads invoke `htm_hcall_wrapper()` with the current selector state and requested operation, parse page or entry-count headers from the returned buffers, and copy the result to user space. Control writes validate small integer inputs, issue the corresponding `H_HTM` operation, and update shadow state only on success. Module exit removes debugfs recursively and frees all buffers.

## Dependencies
The module depends on debugfs, pSeries hypervisor call wrappers, `asm/io.h` for buffer interpretation, and KVM-guest detection to disable unsupported usage.

## Integration points
This is a standalone debug and diagnostics module rather than a core platform service. It integrates with the hypervisor's HTM facility and exposes a userspace-facing control surface under debugfs.

## Risks
All control state is global, so concurrent users share selectors and operation state. Read handlers trust firmware buffer layouts and use fixed-size allocations, making correctness tightly coupled to the documented `H_HTM` output format. Error translation is nuanced, and some failures return `-EBUSY` or zero-length reads that tooling must interpret correctly.

## Test/build signals
The module is gated by `CONFIG_HTMDUMP` and registers through `module_init(htmdump_init)`. Successful runtime behavior creates debugfs files under `htmdump`, rejects KVM guests with `-EOPNOTSUPP`, and allows valid `H_HTM` operations to return structured buffers or update control files.
