# Research: sources/linux/drivers/gpu/drm/i915/display/intel_vga.c

## Purpose

`intel_vga.c` disables and arbitrates legacy VGA display resources for Intel graphics. It turns off the unused VGA plane, cleans up legacy VGA sequencer/misc registers, handles IO/MMIO access differences across platforms, and registers with the Linux VGA arbiter.

## Important APIs/Data Structures

- Public functions: `intel_vga_read()`, `intel_vga_disable()`, `intel_vga_register()`, and `intel_vga_unregister()`.
- Register selection helpers choose GMCH control and VGA control registers: `intel_gmch_ctrl_reg()` and `intel_vga_cntrl_reg()`.
- Access helpers include `intel_vga_get()`, `intel_vga_put()`, `intel_vga_write()`, and PCI decode helpers.
- VGA state is controlled through PCI command/bridge registers, VGA arbiter resources, VGA sequencer registers, miscellaneous output registers, and `VGACNTRL`/`CPU_VGACNTRL`/`VLV_VGACNTRL` MMIO.

## Control Flow

`intel_vga_disable()` first checks whether platform VGA decode is enabled. If VGA display is still active, it reports the owning pipe; if already disabled, it still cleans legacy registers on integrated GPUs because BIOS may leave stale VGA state. For IO-port access, it temporarily enables PCI IO decode and uses VGA arbiter locking on discrete GPUs. It blanks the VGA sequencer, disables VGA memory access, forces MDA decode alignment, restores previous IO decode, updates arbiter legacy decoding for iGPUs, waits briefly, and finally writes `VGA_DISP_DISABLE`.

`intel_vga_register()` installs `intel_vga_set_decode()` as the VGA arbiter callback. The callback disables or enables legacy VGA IO/memory decode differently for discrete and integrated GPUs.

## Dependencies

The file depends on Linux PCI config access, VGA arbiter APIs, low-level port IO, `video/vga.h` register constants, i915 display platform flags, MMIO helpers, and `intel_vga_regs.h`.

## Integration Points

Display initialization calls VGA disable to prevent the legacy plane from interfering with KMS pipes. Driver load/unload registers and unregisters from the VGA arbiter. The arbiter callback integrates with multi-GPU systems where legacy VGA routing must be handed between devices.

## Risks

Legacy VGA decode has platform-specific traps: disabling IO decode too early can hang some laptop reboot paths, while leaving decode active can steal accesses from other GPUs. Integrated and discrete GPUs require different arbiter behavior. The MMIO access workaround applies only to pre-gen5 non-G4X platforms. If the final `VGA_DISP_DISABLE` write is skipped on older hardware, the pipe can remain stuck even when decode is already disabled.

## Test/Build Signals

Build signals include availability of PCI, VGA arbiter, and port IO helpers. Runtime signals include DRM debug messages for VGA plane state, successful boot handoff from vgacon/firmware framebuffer, no RMbus NoClaim errors after power well reset, clean multi-GPU VGA arbitration, and no reboot/shutdown regressions on older integrated platforms.
