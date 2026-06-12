# Research: sources/linux/drivers/net/ethernet/intel/ixgbevf/Makefile

## Purpose
This Makefile defines how the Intel 82599/X540/X550 virtual-function Ethernet driver is built. It creates the `ixgbevf` object when `CONFIG_IXGBEVF` is enabled and conditionally adds IPsec offload support.

## Important APIs/Data Structures
- `obj-$(CONFIG_IXGBEVF) += ixgbevf.o` selects the VF driver object.
- `ixgbevf-y := vf.o mbx.o ethtool.o ixgbevf_main.o` defines the always-built object list for hardware operations, mailbox support, ethtool support, and main netdev/PCI logic.
- `ixgbevf-$(CONFIG_IXGBEVF_IPSEC) += ipsec.o` adds IPsec offload code only for that configuration.

## Control Flow
There is no runtime control flow. The file is a build-time composition layer that decides which translation units are linked into the driver.

## Dependencies
- Depends on Kconfig symbols `CONFIG_IXGBEVF` and `CONFIG_IXGBEVF_IPSEC`.
- The always-built objects must provide the core symbols declared in `ixgbevf.h`; `ipsec.o` must provide the IPsec symbols when the feature is enabled.

## Integration Points
- The conditional `ipsec.o` line matches the `CONFIG_IXGBEVF_IPSEC` declarations/stubs in `ixgbevf.h`.
- The final `ixgbevf.o` object is consumed by the kernel networking driver build as the VF module or built-in driver.

## Risks
- If IPsec symbols are referenced without matching `CONFIG_IXGBEVF_IPSEC` guards, builds with IPsec disabled will fail.
- Any new source file added to the VF driver must be listed here or folded into an existing object path, otherwise its symbols will be absent at link time.

## Test/Build Signals
- Build with `CONFIG_IXGBEVF=m` or `y` should produce `ixgbevf.o`.
- Build both with and without `CONFIG_IXGBEVF_IPSEC` to confirm `ipsec.o` is included only when expected and the inline fallback stubs satisfy non-IPsec builds.
