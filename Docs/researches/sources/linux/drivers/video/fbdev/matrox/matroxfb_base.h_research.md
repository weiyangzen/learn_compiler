# Research: sources/linux/drivers/video/fbdev/matrox/matroxfb_base.h

## Purpose
This header is the shared internal contract for the Matrox fbdev driver family. It defines the central device state, hardware state snapshots, PLL/features structures, output/subdriver interfaces, MMIO helper macros, register offsets, and exported base-driver functions used by the Matrox modules.

## Important APIs and Data Structures
Key structures are `vaddr_t`, `struct my_timming`, `struct matrox_pll_cache`, `struct matrox_pll_limits`, `struct matrox_pll_features`, `struct matroxfb_par`, `struct matrox_DAC1064_features`, `struct mavenregs`, `struct matrox_hw_state`, `struct matrox_accel_data`, `struct matrox_altout`, `struct matrox_bios`, `struct matrox_vsync`, `struct matrox_fb_info`, `struct matrox_switch`, and `struct matroxfb_driver`. It declares `matroxfb_register_driver()`, `matroxfb_unregister_driver()`, `matroxfb_DAC_out()`, `matroxfb_DAC_in()`, `matroxfb_var2my()`, `matroxfb_wait_for_sync()`, and `matroxfb_enable_irq()`. It also defines Matrox MMIO register constants and helper macros such as `mga_inl()`, `mga_outl()`, `mga_fifo()`, and `WaitTillIdle()`.

## Control Flow
The header has no standalone runtime control flow, but it defines the callback flow used by the driver. `matrox_switch` hooks are called by the base driver for chip preinit/reset/init/restore. `matrox_altout` hooks are called during mode computation/program/start and ioctl control handling. `matroxfb_driver` hooks allow optional modules to probe/remove per framebuffer.

## Dependencies
It includes Linux module, fbdev, console, PCI, timer, spinlock, selection, I/O, unaligned access, and optional PowerMac `macmodes.h`. Endianness definitions select the proper `M_OPMODE_*` constants. Optional debug and spinlock macros are controlled by local `#undef` feature toggles.

## Integration Points
All listed Matrox C files include this header directly or indirectly. It binds the base PCI driver to DAC implementations, acceleration, G450 PLL programming, I2C/MAVEN support, and CRTC2. Public structures store framebuffer memory/MMIO mappings, output routes, subdriver data, BIOS/PINS, PLL limits/caches, and saved register state shared across modules.

## Risks
Because this is the shared internal ABI, layout or semantic changes affect every Matrox module. Register constants and busy-wait macros directly touch hardware. The `mga_fifo()` macro is currently a no-op wrapper over a conditionless `do { } while`, so users rely on surrounding hardware behavior rather than an explicit FIFO wait in this source snapshot. Conditional debug and locking macros can substantially change timing and concurrency behavior.

## Test and Build Signals
Build signals are broad: every Matrox object must compile with this header under different Kconfig combinations and architectures. Runtime validation is indirect through successful probe, mode set, acceleration, DAC access, PLL programming, subdriver registration, and IRQ/vsync behavior.
