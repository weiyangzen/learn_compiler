# Research: sources/linux/drivers/gpu/ipu-v3/ipu-smfc.c

## Purpose
This file implements the Sensor Multi FIFO Controller support for IPU v3. SMFC routes CSI or MIPI capture streams into one of four FIFO-backed channels, configures burst and watermark behavior, and gates the SMFC hardware block while channels are active.

## Important APIs and Data Structures
`struct ipu_smfc_priv` owns the MMIO base, spinlock, parent `ipu_soc`, four `ipu_smfc` channel objects, and a shared `use_count`. `struct ipu_smfc` records its channel number, parent private object, and allocation state. Exported APIs are `ipu_smfc_get()`, `ipu_smfc_put()`, `ipu_smfc_map_channel()`, `ipu_smfc_set_burstsize()`, `ipu_smfc_set_watermark()`, `ipu_smfc_enable()`, and `ipu_smfc_disable()`. Register offsets are `SMFC_MAP`, `SMFC_WMC`, and `SMFC_BS`.

## Control Flow
Initialization allocates `ipu_smfc_priv`, maps one page of registers, stores it on `ipu->smfc_priv`, initializes the lock, and wires four channel descriptors. Callers acquire a channel with `ipu_smfc_get()`, configure mapping/burst/watermark registers under the spinlock, then call `ipu_smfc_enable()`. The first enable calls `ipu_module_enable()` for `IPU_CONF_SMFC_EN`; subsequent enables only increment the reference count. Disable decrements the count and disables the module when the count reaches zero.

## Dependencies
The module uses kernel MMIO, spinlocks, devm allocation/ioremap, exported symbols, and IPU-private module gating from `ipu-prv.h`. Public callers see the API through declarations in `<video/imx-ipu-v3.h>` and related IPU capture paths.

## Integration Points
Capture drivers use SMFC channels as part of CSI-to-memory pipelines. The implementation stores private state in `struct ipu_soc`, relies on the IPU core for module enable/disable, and exports channel configuration functions for other IPU components.

## Risks
The register field sizes are not range-checked: invalid burst, watermark, CSI, or MIPI values can overwrite adjacent channel fields. `ipu_smfc_disable()` decrements before clamping negative counts, so extra disables can briefly underflow the count and mask misuse. Channel allocation only tracks `inuse`; it does not validate whether the channel is currently enabled before `put()`.

## Test/Build Signals
Build success verifies exported symbols and private header alignment. Runtime signals include successful capture channel allocation, correct CSI/MIPI stream routing, stable FIFO watermark behavior, no `-EBUSY` surprises for unused channels, and balanced enable/disable calls that leave the SMFC module clock-gated when idle.
