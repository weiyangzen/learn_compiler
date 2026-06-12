# Research: sources/linux/drivers/infiniband/ulp/ipoib/Kconfig

## Purpose
`ipoib/Kconfig` defines configuration options for the IP-over-InfiniBand driver, connected mode support, general debugging, and data-path debugging. These symbols control whether IPoIB builds and which optional source files/features are compiled.

## Important APIs/Data Structures
- `config INFINIBAND_IPOIB` is a tristate option depending on `NETDEVICES && INET`; it enables the IPoIB network driver.
- `config INFINIBAND_IPOIB_CM` is a bool depending on IPoIB; it enables connected-mode support and requires runtime switching through the network interface mode sysfs attribute.
- `config INFINIBAND_IPOIB_DEBUG` is a bool, visible under `EXPERT`, depending on IPoIB, defaulting to `y`; it compiles debug code and debugfs support.
- `config INFINIBAND_IPOIB_DEBUG_DATA` depends on debug support and adds data-path debug instrumentation with expected performance cost.

## Control Flow
During configuration, enabling the base IPoIB symbol makes the driver buildable as built-in or module. Connected mode and debug options become available only when base IPoIB is enabled. The selected symbols are consumed by `ipoib/Makefile` to include optional objects such as `ipoib_cm.o` and `ipoib_fs.o`, and by C preprocessor conditionals in IPoIB sources outside this work item.

## Dependencies
The base option requires network device and IPv4/INET infrastructure. Connected mode, debug, and data debug depend on the base IPoIB driver. Debug support also interacts with debugfs and module parameters described in the help text, though those implementation files are outside this listed set.

## Integration Points
`drivers/infiniband/ulp/Makefile` descends into `ipoib/` when `CONFIG_INFINIBAND_IPOIB` is selected. `ipoib/Makefile` uses these symbols to compose `ib_ipoib.o`. Runtime behavior integrates with `/sys/class/net/ibXXX/mode`, interface MTU changes, debug module parameters, and debugfs entries created by the compiled driver.

## Risks
Connected mode can cause packet drops for multicast and UD traffic unless destination MTUs are constrained, as called out in the help text. Enabling data-path debug can reduce performance even when output is disabled. Default-on debug under `EXPERT` changes build contents and should be considered in minimal or performance-sensitive builds.

## Test/Build Signals
Build signals include menuconfig visibility under the right dependencies, `ib_ipoib` building as module or built-in, `ipoib_cm.o` inclusion when connected mode is enabled, and `ipoib_fs.o` inclusion when debug is enabled. Runtime signals include IPoIB interface creation, sysfs mode switching for connected mode, MTU changes, module debug parameters, and debugfs directory creation when debug support is compiled.
