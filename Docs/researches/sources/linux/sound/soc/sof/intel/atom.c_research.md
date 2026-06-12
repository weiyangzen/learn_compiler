# Research: sources/linux/sound/soc/sof/intel/atom.c

## Purpose
This file implements the shared Atom HiFi endpoint hardware operations used by Atom-class SOF platforms. It handles mailbox IPC, interrupt bottom halves, DSP reset/run control, firmware panic dumping, machine selection, and SSP DAI definitions.

## Important APIs/Data Structures
Exported APIs include `atom_irq_handler`, `atom_irq_thread`, `atom_send_msg`, `atom_get_mailbox_offset`, `atom_get_window_offset`, `atom_run`, `atom_reset`, `atom_dump`, `atom_machine_select`, `atom_set_mach_params`, and `atom_dai`. `atom_dai` defines six SSP ports with playback and capture channel ranges. Internal helpers include `atom_get_registers`, `atom_host_done`, `atom_dsp_done`, and `fixup_tplg_name`.

## Control Flow
The hard IRQ reads IPCX/IPCD. DONE replies and BUSY messages mask the corresponding interrupt bits and wake the threaded handler. The thread processes DSP replies under `sdev->ipc_lock`, acknowledges them with `atom_dsp_done`, handles DSP-originated messages or panic notifications, then acknowledges host processing with `atom_host_done`. Sending an IPC writes the host mailbox and sets IPCX BUSY. Reset stalls the DSP and selects the reset vector; run clears stall and waits for the core to leave wait mode.

## Dependencies
The code depends on Atom SHIM register definitions from `shim.h`, memory offsets from `atom.h`, SOF mailbox helpers, IPC core helpers, Xtensa panic structures, ACPI machine matching, Intel DSP driver selection, and Baytrail CR platform quirks.

## Integration Points
Baytrail/Cherrytrail and Merrifield-style platform files install these exported callbacks in their `snd_sof_dsp_ops`. `atom_machine_select()` bridges ACPI machine matching to topology filename selection and adjusts Baytrail-CR topology names from the default SSP to `ssp0`.

## Risks
IPC correctness depends on precise mask, BUSY, and DONE ordering in interrupt context. Panic offset extraction uses encoded mailbox offsets and must match firmware layout. `fixup_tplg_name()` assumes a `.tplg` extension and only splits at the first dot, so unusual topology names can fail. Machine parameter mutation changes the matched ACPI machine object in place.

## Test/Build Signals
Build coverage comes from `CONFIG_SND_SOC_SOF_INTEL_ATOM_HIFI_EP`. Runtime signals include successful shared IRQ registration by platform files, IPC replies completing, DSP panic dumps printing Xtensa oops and stack data, and ACPI machine selection producing a valid topology filename.
