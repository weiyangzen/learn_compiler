# Research: sources/linux/drivers/gpu/drm/i915/gvt/cmd_parser.c

## Purpose
`cmd_parser.c` scans guest ring buffers, batch buffers, indirect contexts, and engine contexts before GVT submits work to hardware. It validates commands, audits graphics addresses, patches unsafe or virtualized operations, shadows batch buffers, updates virtual MMIO state, and records pending virtual interrupt events.

## Important APIs and Data Structures
Public APIs are `intel_gvt_init_cmd_parser()`, `intel_gvt_clean_cmd_parser()`, `intel_gvt_scan_and_shadow_ringbuffer()`, `intel_gvt_scan_and_shadow_wa_ctx()`, `intel_gvt_update_reg_whitelist()`, and `intel_gvt_scan_engine_context()`. Core internal types include `struct cmd_info`, `struct cmd_entry`, `struct parser_exec_state`, decode descriptors, and `struct mi_display_flip_command_info`. The large `cmd_info[]` table maps opcodes to names, fixed/variable lengths, engine masks, device masks, address bitmaps, handlers, and valid lengths.

## Control Flow
Initialization builds a hash table of command entries for the current device type. A workload scan first copies the guest ring segment into a shadow scan buffer, initializes `parser_exec_state`, and loops from ring head to tail. Each command is decoded by engine-specific opcode rules, looked up in the hash table, traced, length-checked, handled if needed, and then advances IP unless the handler owns control flow. MI batch-buffer-start can copy a guest batch into a shadow GEM object, scan it recursively, and return on batch-buffer-end. WA and engine context scans use the same parser over shadowed context memory. Cleanup frees command-table entries.

## Dependencies
The parser depends on GVT GTT translation, guest GPA reads, GGTT range validation, virtual MMIO metadata, workload structures, i915 GEM shmem objects, engine metadata, display register definitions, and trace/debug macros. It consumes virtual display and IRQ state for MI display flip and interrupt event emulation.

## Integration Points
The scheduler/execlist submission path calls the scan/shadow APIs before workloads are submitted. MMIO handlers provide command-accessible and write-patch policy. Display emulation consumes flip-done events set here. Shadow batch buffers are attached to the workload for later submission or cleanup. `intel_gvt_update_reg_whitelist()` uses hardware default contexts to discover command-accessible registers.

## Risks
This file is security-sensitive: guest commands can carry arbitrary addresses and register writes, so address audit and MMIO permission logic must be correct. Command length tables must match hardware encodings or the parser can desynchronize. Batch-buffer recursion and return-state handling are subtle, especially second-level and chained batches. Some handlers intentionally convert commands to `MI_NOOP`, which must preserve guest-visible semantics. The register whitelist discovery path depends on default context format.

## Test and Build Signals
Build signals include successful compilation of the large command table against supported opcodes and registers. Runtime signals include parser errors with command dumps, malicious address reports, unknown opcode logs, trace events, and successful workload submission after scanning. Guest graphics workloads, display flips, and GVT debug logs provide integration coverage.
