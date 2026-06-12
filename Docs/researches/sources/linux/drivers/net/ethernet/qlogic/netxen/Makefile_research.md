# Research: sources/linux/drivers/net/ethernet/qlogic/netxen/Makefile

## Purpose
- Defines the NetXen NIC module object and the source files linked into it.
- Keeps all NetXen implementation files behind the `CONFIG_NETXEN_NIC` Kconfig symbol.

## Important APIs/Data Structures
- `obj-$(CONFIG_NETXEN_NIC) := netxen_nic.o` declares the final Kbuild target.
- `netxen_nic-y` composes the module from hardware access, main driver, initialization, ethtool, and context-management objects.
- Listed objects are `netxen_nic_hw.o`, `netxen_nic_main.o`, `netxen_nic_init.o`, `netxen_nic_ethtool.o`, and `netxen_nic_ctx.o`.

## Control Flow
- When `CONFIG_NETXEN_NIC` is enabled, Kbuild descends into this directory and links the listed objects into `netxen_nic`.
- The object order establishes link availability for symbols shared among the files, while function registration is controlled by the C code.

## Dependencies
- Depends on the parent QLogic Makefile dispatch and `CONFIG_NETXEN_NIC`.
- Depends on all listed C files compiling against shared NetXen headers.

## Integration Points
- Includes the two files in this work item, `netxen_nic_ctx.o` and `netxen_nic_ethtool.o`, in the final driver.
- Connects context/ethtool implementation to the main PCI/netdev driver and low-level hardware access code.

## Risks
- Omitting an object here can leave exported prototypes unresolved or remove registered functionality.
- Adding source files without updating this list prevents them from participating in the module.
- Kbuild target naming must remain consistent with module aliases and user expectations.

## Test/Build Signals
- Build signal is successful creation of `netxen_nic.o` or `netxen_nic.ko` with all listed objects linked.
- A symbol-resolution failure involving context or ethtool functions would point directly to this composition list.
- Runtime signals are indirect: ethtool operations and context creation are available only if their objects were linked.
