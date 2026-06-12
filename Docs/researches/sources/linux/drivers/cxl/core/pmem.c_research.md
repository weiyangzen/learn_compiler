# Research: sources/linux/drivers/cxl/core/pmem.c

## Purpose
This file provides the CXL-to-LIBNVDIMM bridge objects used for persistent-memory integration. It creates a root-side `cxl_nvdimm_bridge` device and per-memdev `cxl_nvdimm` devices so higher layers can attach an NVDIMM bus and DIMM-like objects to CXL PMEM-capable hardware.

## Important APIs and Data Structures
Two device types are defined here: `cxl_nvdimm_bridge_type` and `cxl_nvdimm_type`.

Important helpers are `to_cxl_nvdimm_bridge()`, `cxl_find_nvdimm_bridge()`, `__devm_cxl_add_nvdimm_bridge()`, `is_cxl_nvdimm()`, `to_cxl_nvdimm()`, and `devm_cxl_add_nvdimm()`.

Each object uses a dedicated `lock_class_key` so bridge and nvdimm device mutexes have distinct lockdep classes.

## Control Flow
Bridge creation starts in `__devm_cxl_add_nvdimm_bridge()`. It rejects builds without `CONFIG_CXL_PMEM`, allocates a bridge object with an IDA-assigned ID, names it `nvdimm-bridge%d`, adds the device, verifies that a driver bound to it, and registers managed cleanup.

Per-memdev DIMM creation starts in `devm_cxl_add_nvdimm()`. It first locates the root-associated bridge with `cxl_find_nvdimm_bridge()`, then under the root `uport_dev` lock and bridge device lock verifies that the bridge driver has installed an `nvdimm_bus`.

If the bridge is ready, the function allocates a `cxl_nvdimm`, points it back at the memdev, synthesizes a serial-derived device ID string, names the device `pmem%d`, adds it, and registers `cxlmd_release_nvdimm()` as the managed teardown hook.

Teardown clears the cross-pointers between memdev, bridge, and cxl_nvdimm, unregisters the child device, and drops the bridge reference.

## Dependencies
This file depends on core CXL port/root discovery, memdev objects from `memdev.c`, and the generic CXL bus/device model from `core.h`.

It also depends conceptually on an external bridge driver attaching to `cxl_nvdimm_bridge_type` and populating `cxl_nvb->nvdimm_bus`; this file only creates the device-model hooks.

Kernel dependencies include IDA allocation, device registration, lockdep classes, and standard device-managed cleanup.

## Integration Points
`cxl_find_nvdimm_bridge()` ties any descendant port back to the root bridge device, making PMEM attachment topology-driven rather than memdev-local only.

`devm_cxl_add_nvdimm()` is the main bridge from a `cxl_memdev` created in `memdev.c` to a LIBNVDIMM-facing child object.

The bridge-attach check in `cxl_nvdimm_bridge_failed_attach()` makes driver binding part of the success condition for the bridge device itself.

## Risks
Bridge creation can succeed at the device-model level but still be treated as failure if no driver attaches. That is correct for this design, but it creates a tight startup dependency on driver probe ordering.

`devm_cxl_add_nvdimm()` requires both the root port lock and the bridge device lock to see a consistent `nvdimm_bus` state. Any missed locking discipline in related code would create hard-to-debug attach races.

The DIMM device ID is derived from the memdev serial formatted as hex. That is stable enough for this file’s assumptions, but still depends on serial uniqueness.

## Test and Build Signals
There are no tests in this file.

The clearest build/runtime signals are `CONFIG_CXL_PMEM`, successful device creation of `nvdimm-bridge*` and `pmem*`, and attach failures that return `-ENODEV` when no bridge driver or NVDIMM bus is present.
