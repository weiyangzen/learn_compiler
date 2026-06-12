# Research: sources/linux/drivers/net/ethernet/intel/igb/Makefile

## Purpose
This Makefile defines the kernel build target for the Intel 82575-family `igb` Ethernet driver. It maps `CONFIG_IGB` to the `igb.o` module/built-in object and lists the compilation units linked into that object.

## Important APIs and Data Structures
- `obj-$(CONFIG_IGB) += igb.o` controls whether the driver object is built.
- `igb-y := ...` lists the object files that form the driver: main netdev logic, ethtool, shared MAC/NVM/PHY/mailbox code, i210 support, PTP, HWMON, and XSK support.
- The listed files from this work item are `e1000_82575.o`, `e1000_mac.o`, `e1000_mbx.o`, and `e1000_i210.o`; headers in the same directory shape their shared interfaces.

## Control Flow
There is no runtime control flow. Build flow is controlled by Kbuild: when `CONFIG_IGB` is enabled, Kbuild compiles each `igb-y` source into an object and links them into `igb.o`.

## Dependencies
The Makefile depends on kernel Kbuild conventions and the `CONFIG_IGB` configuration symbol. The object list assumes the corresponding source files exist and compile under the same driver-local include context.

## Integration Points
This is the build integration point for the whole IGB driver. Adding or removing a source file from `igb-y` changes which implementation units provide symbols to the final driver object.

## Risks
- `igb_hwmon.o` is always listed in `igb-y`; its source may internally depend on configuration guards, so build compatibility depends on that file's own handling.
- Missing any shared implementation object would create unresolved symbols from operation tables or driver entry points.
- Reordering usually should not matter for normal kernel object links, but duplicate symbols across files would fail at link time.

## Test and Build Signals
The primary signal is a successful kernel or module build with `CONFIG_IGB=y` or `m`. Link failures would indicate missing object coverage, unresolved shared-code references, or duplicate definitions.
