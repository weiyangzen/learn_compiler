# Research: sources/linux/drivers/misc/ibmasm/Makefile

## Purpose
Defines the kernel build composition for the IBM ASM service processor driver.

## Important APIs/Data Structures
The Makefile sets `obj-$(CONFIG_IBM_ASM) := ibmasm.o` and composes `ibmasm-y` from `module.o`, `ibmasmfs.o`, `event.o`, `command.o`, `remote.o`, `heartbeat.o`, `r_heartbeat.o`, `dot_command.o`, and `lowlevel.o`. It conditionally adds `uart.o` when `CONFIG_SERIAL_8250` is enabled.

## Control Flow
There is no runtime control flow. Build flow links the listed object files into one `ibmasm.o` module/built-in object. UART support is compiled only when the 8250 serial core is available.

## Dependencies
Depends on Kbuild variables `CONFIG_IBM_ASM` and `CONFIG_SERIAL_8250`. The object list reflects cross-file symbols declared in `ibmasm.h`.

## Integration Points
Controls whether the PCI driver, ibmasmfs filesystem, command processing, heartbeat handling, remote input support, and low-level I2O transport are present together. The conditional UART object matches no-op macros in `ibmasm.h` when serial support is absent.

## Risks
Missing any listed object would leave unresolved symbols or remove a runtime feature. Adding `uart.o` without serial support would fail to link against 8250 APIs; omitting it with serial support disables SP UART registration.

## Test/Build Signals
Build signals are successful `CONFIG_IBM_ASM=m/y` compilation and correct conditional inclusion of `uart.o`. Runtime module load should register the PCI driver and ibmasmfs only when the built object includes all required parts.
