# Research: sources/linux/drivers/gpu/drm/radeon/evergreen.h

## Purpose

`evergreen.h` is the private Radeon driver header that exposes selected Evergreen-family helper routines to other Radeon source files. It forward-declares the minimal structures needed by those prototypes and defines the header guard for the Evergreen ASIC support interface.

The header intentionally contains declarations rather than implementation. Its role is to make cross-file integration possible while keeping most Evergreen internals private to implementation files such as `evergreen.c`.

## Important APIs and Data Structures

- Forward declarations:
  - `struct evergreen_mc_save` is an opaque save-state object used by memory-controller stop/resume calls.
  - `struct evergreen_power_info` is an opaque Evergreen power-info structure returned by `evergreen_get_pi()`.
  - `struct radeon_device` is the central Radeon device object passed to all exported routines.
- Display and status APIs:
  - `evergreen_is_display_hung()` checks display-controller progress.
  - `evergreen_print_gpu_status_regs()` prints GPU status registers for diagnostics.
- Memory-controller APIs:
  - `evergreen_mc_stop()` and `evergreen_mc_resume()` bracket sensitive MC programming or reset sequences.
  - `evergreen_mc_wait_for_idle()` polls MC idle state.
  - `evergreen_mc_program()` programs MC aperture and related registers.
  - `evergreen_mc_init()` discovers VRAM width/size and memory placement.
- IRQ and reset APIs:
  - `evergreen_irq_suspend()` disables IRQ state and stops RLC as part of suspend/reset handling.
  - `evergreen_gpu_pci_config_reset()` performs a hard reset through PCI config space.
  - `evergreen_gpu_check_soft_reset()` returns a bitmask of blocks needing reset.
- PCIe and ASPM APIs:
  - `evergreen_fix_pci_max_read_req_size()` normalizes invalid PCIe read-request sizes.
  - `evergreen_pcie_gen2_enable()` enables Gen2 link speed when supported and allowed.
  - `evergreen_program_aspm()` configures ASPM-related link and PHY settings.
- RLC APIs:
  - `sumo_rlc_init()` and `sumo_rlc_fini()` allocate/free RLC support buffers for Sumo/Fusion style paths.
  - `evergreen_rlc_resume()` loads RLC microcode and starts the RLC.
- Miscellaneous:
  - `evergreen_get_number_of_dram_channels()` decodes the hardware DRAM-channel count.
  - `evergreen_get_pi()` returns the Evergreen power-info block associated with the device.

## Control Flow

This header does not contain executable control flow. It shapes control flow by publishing function prototypes that other Radeon modules can call during initialization, suspend/resume, reset, display handling, power management, and diagnostics.

A typical external caller includes this header, holds or obtains a `struct radeon_device *`, and calls the appropriate Evergreen routine. For example, reset code can call `evergreen_gpu_check_soft_reset()` before choosing a reset path, memory setup can call `evergreen_mc_init()` and `evergreen_mc_program()`, and suspend code can call `evergreen_irq_suspend()` or RLC cleanup helpers.

The header also preserves type opacity. Callers know that `struct evergreen_mc_save` and `struct evergreen_power_info` exist, but the header does not expose their fields. That keeps direct state manipulation out of unrelated translation units.

## Dependencies

- The header depends on C declarations for `bool` and `u32` being available before or through the including context, as is normal in the Linux kernel/Radeon source tree.
- It depends on the broader Radeon driver providing definitions for `struct radeon_device`, `struct evergreen_mc_save`, and `struct evergreen_power_info` in implementation or other private headers.
- It has no direct include statements beyond its header guard, so include ordering in callers must already provide kernel integer and boolean types.

## Integration Points

- `evergreen.c` provides the implementations for the declarations in this header.
- Other Radeon ASIC-family files can use these declarations to share common Evergreen-era routines, especially for Northern Islands or Fusion derivatives that reuse pieces of Evergreen MC, reset, RLC, PCIe, and display handling.
- The header is part of the private driver boundary, not a UAPI header. It should be included only by in-kernel Radeon driver sources that need these helpers.

## Risks

- Prototype drift between this header and `evergreen.c` would break compilation or, worse, cause incorrect calls if declarations are manually duplicated elsewhere.
- Because the header omits includes for type definitions, it relies on the surrounding driver include order. Moving it into a different context without the usual kernel/Radeon types could create build failures.
- Forward-declared opaque types are useful for encapsulation, but callers cannot allocate or inspect them without the full definition. Any new API requiring direct field access would need a different header boundary.
- The declarations expose low-level hardware operations. Misuse by callers, such as calling MC stop/resume out of order or invoking reset helpers while rings are active without preparation, can destabilize the device.

## Test and Build Signals

- Build signal: every translation unit that includes `evergreen.h` should compile without unknown `bool`, `u32`, or struct type errors.
- Link signal: all declared functions must have exactly one compatible implementation available in the Radeon driver build.
- Runtime signal is indirect: successful initialization, suspend/resume, reset, PCIe setup, RLC setup, and MC programming through callers of these prototypes indicate that the interface remains consistent with its implementation.
- Header hygiene signal: no checklist, generated documentation, or unrelated declarations should be added here unless another Radeon source file requires them.
