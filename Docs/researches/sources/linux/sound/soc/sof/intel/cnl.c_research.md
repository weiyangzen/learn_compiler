# Research: sources/linux/sound/soc/sof/intel/cnl.c

## Purpose
This file provides CannonLake-class HDA/cAVS support and is also used for JasperLake descriptors. It adds sideband IPC3 and IPC4 handling, CNL-specific operation initialization, IPC dump helpers, and chip descriptors for CNL and JSL.

## Important APIs/Data Structures
Important exports are `cnl_ipc_irq_thread`, `cnl_ipc4_irq_thread`, `cnl_ipc_send_msg`, `cnl_ipc4_send_msg`, `cnl_ipc_dump`, `cnl_ipc4_dump`, `sof_cnl_ops`, `sof_cnl_ops_init`, and `jsl_chip_info`. `cnl_chip_info` and `jsl_chip_info` describe core counts, IPC registers, ROM status, SSP/SoundWire layout, D0I3 offset, interrupt callbacks, code-loader initialization, and platform strings.

## Control Flow
IPC3 and IPC4 IRQ threads read sideband host/DSP registers, distinguish DSP acknowledgements from DSP-originated messages, process replies only after firmware boot completes, handle panic messages, and acknowledge host or DSP completion. IPC4 send defers the message if the TX register is busy, otherwise writes optional mailbox data plus extension and primary registers. IPC3 send compresses PM_GATE messages into compact register-only IPCs when possible; otherwise it writes the mailbox and kicks the busy bit.

## Dependencies
The file depends on HDA common ops, HDA IPC bit definitions, SOF IPC4 structures, tracepoints, SoundWire helper callbacks, code-loader helpers, D0I3 power-state handlers, and cAVS/ACE register definitions from HDA headers.

## Integration Points
`sof_cnl_ops_init()` copies `sof_hda_common_ops`, installs IPC3 or IPC4 callbacks based on `sdev->pdata->ipc_type`, configures IPC4 firmware data, sets DAI operations, and hooks firmware boot/core-get routines. The descriptors are consumed by PCI platform files and HDA common code through `get_chip_info()`.

## Risks
Delayed IPC4 transmit uses `hdev->delayed_ipc_tx_msg`; lost or overwritten delayed messages can break IPC sequencing. PM_GATE compact IPCs bypass mailbox payload handling and must match firmware expectations. Boot-time panic recovery changes `non_recoverable` based on boot iteration, so incorrect boot state can hide real failures or overreport recoverable ones.

## Test/Build Signals
Build coverage requires `CONFIG_SND_SOC_SOF_INTEL_CNL` or platforms selecting it. Runtime signals include working IPC3 and IPC4 register dumps, SoundWire link count callbacks, CNL/JSL descriptor selection, and firmware boot through `hda_dsp_cl_boot_firmware`.
