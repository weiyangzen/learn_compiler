# Research: sources/linux/tools/testing/cxl/test/hmem_test.c

## Purpose

`hmem_test.c` optionally registers a mock `hmem_platform` device for cxl_test coverage of DAX hmem integration.

## Important APIs/Data Structures

Module parameter `hmem_test` enables or disables registration. `hmem_test_device` is a static `struct hmem_platform_device` with platform device name `hmem_platform`, id `1`, release callback, and initialized work item. `hmem_test_init()` and `hmem_test_exit()` register/unregister the platform device.

## Control Flow

If `hmem_test` is false, init and exit are no-ops. If true, init registers the platform device; exit unregisters it. The release callback zeros the static device container.

## Dependencies

It depends on module parameters, workqueue definitions, platform-device APIs, and the DAX hmem bus header included from the driver tree.

## Integration Points

`test/Kbuild` links this file into the `cxl_test` module. `cxl.c` calls the init/exit hooks as part of broader test topology setup.

## Risks

The static device is zeroed on release, so repeated enable/disable assumptions need care. The work function is empty because this is a registration probe, not a functional hmem implementation. The module parameter is read-only after load.

## Test/Build Signals

With `hmem_test=1`, successful platform registration indicates the path works. Build success validates DAX hmem header compatibility.
