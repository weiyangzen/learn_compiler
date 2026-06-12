# Research: sources/linux/sound/pci/cs46xx/cs46xx_dsp_task_types.h

## Purpose

This header defines the DSP task-tree control-block layouts used by the CS46xx SP OS scheduler. It captures the foreground, background, and hyper-foreground task context data that the host initializes in DSP parameter memory before starting DSP execution.

## Important APIs/Data Structures

- Execution-mode and stack constants include `HFG_FIRST_EXECUTE_MODE`, `HFG_CONTEXT_SWITCH_MODE`, stack-size limits, active-count increments, and `HOSTFLAGS_DISABLE_BG_SLEEP`.
- `struct dsp_hf_save_area` stores the minimal register context for hyper-foreground execution.
- `struct dsp_tree_link` stores sibling and child SCB links plus task entry/local parameter pointers.
- `struct dsp_task_tree_data` stores task cadence, active counts, active flag location, link-update hooks, save-area pointer, and data-stack pointer.
- `struct dsp_interval_timer_data` models interval timer period and counters.
- `struct dsp_task_tree_context_block` stores a larger context-save block, including stack slots, RFE/RBA/DC, stream registers, accumulators, aux registers, and MAC mode.
- `struct dsp_task_tree_control_block` aggregates context, links, scheduling data, context block, and interval timer into the complete tree-header object.

## Control Flow

There is no executable code in this header. The control flow is encoded in the task-tree link and scheduling fields. `dsp_spos.c` builds concrete foreground and background `dsp_task_tree_control_block` instances in `cs46xx_dsp_scb_and_task_init()`, fills symbol-derived entry points such as `FGTASKTREEHEADERCODE`, `TASKTREEHEADERCODE`, and `TASKTREETHREAD`, then writes the blocks to fixed DSP parameter addresses.

## Dependencies

The header includes `cs46xx_dsp_scb_types.h` for endian-aware 16-bit field allocation. It depends on kernel `u32` and `u16` aliases. Its structures are pulled into `cs46xx_dsp_spos.h` and then used by `dsp_spos.c`.

## Integration Points

The task-tree structures integrate with `dsp_spos.h` fixed addresses like `FG_TASK_HEADER_ADDR`, `BG_TREE_SCB_ADDR`, `FG_STACK`, `BG_STACK`, `TCBData`, `HFGFlags`, and `TCBContextBlk`. They also integrate with firmware symbols loaded by `cs46xx_dsp_load_module()`; without those symbols, task-tree creation fails.

## Risks

- Field ordering must match firmware expectations exactly. A one-word offset error can make the DSP scheduler jump to the wrong entry point or corrupt saved context.
- Some stack-size comments say values need proper computation, which implies historical fragility around task-tree stack bounds.
- The active-count and sleep constants are intended for specific task levels; using sleep/suspend increments on the wrong tree can stall DSP processing.
- Because the structures are cast to `u32 *`, host endianness and 16-bit packing must remain consistent with the DSP memory contract.

## Test/Build Signals

Building the new DSP path validates structure references. Runtime test signals are successful creation of `sposCB`, `FGtaskTreeHdr`, and `BGtaskTreeHdr`, no missing firmware-symbol errors during `cs46xx_dsp_scb_and_task_init()`, DSP startup reaching `snd_cs46xx_proc_start()`, and functioning PCM interrupts after task-tree execution begins.
