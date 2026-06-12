# Research: sources/linux/arch/powerpc/platforms/embedded6xx/wii.c

## Purpose
Implements Wii board support including hardware-register mapping, reset and GPIO-driven power control, Hollywood PIC hookup, and board-child probing. It is the machine-descriptor file for the Nintendo Wii.

## Important APIs/Data Structures
Defines `wii_ioremap_hw_regs()`, `wii_setup_arch()`, `wii_restart()`, `wii_power_off()`, `wii_pic_probe()`, `wii_probe()`, `wii_shutdown()`, `wii_device_probe()`, and `define_machine(wii)`. It keeps mapped pointers to the Hollywood control and GPIO blocks in `hw_ctrl` and `hw_gpio`.

## Control Flow
Probe accepts the platform, while setup maps the control and GPIO blocks from OF using specific compatibles. Restart asserts the system reset bit in the control block, power-off manipulates shutdown GPIO ownership/direction/output bits, IRQ initialization delegates to `hlwd_pic_probe()`, and shutdown quiesces the Hollywood PIC before halt or reboot.

## Dependencies
Depends on OF resource lookup, the Hollywood PIC implementation, low-level MMIO access, and fixed register semantics for the Wii control/GPIO hardware blocks. It also uses generic machine-descriptor and OF platform-bus infrastructure.

## Integration Points
Integrates `hlwd-pic.c` as the IRQ root and publishes OF child devices through the machine device initcall. The board file is also the only place that ties platform power semantics to Hollywood GPIO ownership rules.

## Risks
The file hardcodes register meanings for shutdown and reset, so bit misuse can leave the system powered or reset unexpectedly. Failures to map the control or GPIO nodes also directly undermine core machine functionality because there are few fallbacks.

## Test/Build Signals
Build signal is successful compilation when `CONFIG_WII` is selected. Runtime signal is correct IRQ delivery through Hollywood, functioning reset and power-off behavior, and proper OF child-device population on Wii hardware.
