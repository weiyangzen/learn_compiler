# Research: sources/linux/drivers/media/platform/amphion/vpu_imx8q.c

## Purpose

This file provides i.MX8Q-family SoC glue for the Amphion VPU driver. It configures shared VPU registers, sets up decoder/encoder hardware blocks, resets blocks, builds common firmware system configuration, boots M0 firmware cores, checks power state, annotates firmware images, validates firmware memory regions, and applies SCU fuse-based codec/format availability when enabled.

## Important APIs/Data Structures

- Register offset constants come from `vpu_imx8q.h` and are used by parent `vpu_writel()` and per-core `csr_writel()` helpers.
- `vpu_imx8q_setup()`, `vpu_imx8q_setup_dec()`, and `vpu_imx8q_setup_enc()` are parent-resource setup callbacks.
- `vpu_imx8q_reset()` clears shared cache and decoder reset state.
- `vpu_imx8q_set_system_cfg_common()` fills `struct vpu_rpc_system_config` with Malone/Windsor base addresses, IRQ pins, cache bases, and pixel interface base.
- `vpu_imx8q_boot_core()`, `vpu_imx8q_get_power_state()`, and `vpu_imx8q_on_firmware_loaded()` handle core boot and firmware image metadata.
- `vpu_imx8q_check_memory_region()` classifies firmware-relative address ranges as cached, uncached, or invalid.
- Under `CONFIG_IMX_SCU`, `vpu_imx8q_check_codec()` and `vpu_imx8q_check_fmt()` read fuses to disable unavailable encoder/decoder capabilities.

## Control Flow

- Parent device reference callbacks in `vpu_drv.c` call setup/reset functions when the first VPU/encoder/decoder user appears.
- Core boot writes the firmware physical address to the core CSR and clears CPUWAIT. Boot completion is detected asynchronously through mailbox ISR completion in `vpu_core.c`/`vpu_msgs.c`.
- Firmware loading calls `vpu_imx8q_on_firmware_loaded()` to patch platform type, core id, and a flag into the firmware buffer before boot.
- RPC initialization calls `vpu_imx8q_set_system_cfg_common()` through decoder/encoder adapters to expose hardware layout to firmware.
- Device-tree reserved RPC memory is validated through `vpu_imx8q_check_memory_region()` before the core probe accepts it.
- Fuse checks run during core probe and format enumeration through interface callbacks.

## Dependencies

- Uses `vpu_core.h` CSR helpers and `vpu_drv.c` parent MMIO helpers.
- Uses register and system-config definitions from `vpu_imx8q.h`.
- Optional SCU path depends on i.MX firmware IPC headers and `imx_scu_call_rpc()`.
- Consumed through `vpu_resources` callbacks in `vpu_drv.c` and `vpu_iface_ops` in `vpu_rpc.c`.

## Integration Points

- `vpu_drv.c` installs these functions in `imx8qxp_res` and `imx8qm_res`.
- `vpu_rpc.c` uses i.MX8Q check/boot/power/memory hooks for both encoder and decoder interface ops.
- `vpu_malone.c` calls `vpu_imx8q_set_system_cfg_common()` and `vpu_imx8q_check_fmt()` for decoder-specific setup.
- Core probe relies on memory-region validation to ensure RPC memory is uncached from firmware view.

## Risks

- MMIO register offsets and magic values are SoC-specific; using them on the wrong compatible can hang firmware or leave blocks in reset.
- Firmware image patch offsets `p[16..18]` assume a fixed firmware header contract.
- Memory-region validation uses firmware-relative ranges; incorrect boot base or reserved memory placement can reject valid memory or accept invalid memory.
- Fuse handling is compiled out without `CONFIG_IMX_SCU`, so unsupported hardware blocks may only be caught later by firmware or platform behavior.

## Test/Build Signals

- Build signal: both SCU and non-SCU configurations compile, with fallback codec/format checks returning true when SCU is absent.
- Probe signal: core probe succeeds only when memory region checks pass and fuse checks allow the core.
- Boot signal: firmware boot completes after CSR writes and reports a firmware version.
- Capability signal: HEVC/H.264/encoder formats disappear when corresponding fuses indicate disabled hardware.
