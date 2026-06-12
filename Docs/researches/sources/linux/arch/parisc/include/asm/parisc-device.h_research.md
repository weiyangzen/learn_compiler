# Research: sources/linux/arch/parisc/include/asm/parisc-device.h

## Purpose
Architecture header that defines PARISC PARISC device model structures and platform-driver matching metadata.

## Important APIs/Data Structures
Named structures: `struct parisc_device`, `struct resource`, `struct parisc_device_id`, `struct parisc_driver`, `struct device`, `struct device_driver`. Defined inline/local routines: `parisc_pathname`, `parisc_set_drvdata`, `parisc_get_drvdata`. Important macros/constants: `to_parisc_device`, `to_parisc_driver`, `parisc_parent`.

## Control Flow
Most logic is compile-time: macros, inline helpers, and declarations are selected by preprocessor guards and then inlined into callers. The visible feature split is controlled by `CONFIG_64BIT`.

## Dependencies
Direct include dependencies: `linux/device.h`. Behavior/layout depends on config guards such as `CONFIG_64BIT`.

## Integration Points
Integrated by inclusion from PARISC platform code and generic kernel subsystems that need architecture-specific types, constants, or inline helpers.

## Risks
Because this is a shared architecture header, small macro or layout changes have wide blast radius across callers. Structure and typedef definitions are ABI- or layout-sensitive for any assembly, firmware, or userspace-facing code that consumes them. Configuration splits under `CONFIG_64BIT` need coverage because one variant can rot while another remains buildable.

## Test/Build Signals
Signals are mostly indirect: successful inclusion in full-kernel builds and behavior of the subsystems that consume the declarations here.
