# Research: sources/linux/drivers/media/platform/mediatek/mdp3/mtk-mdp3-cmdq.c

## Purpose
Builds and submits MDP3 command-queue packets from SCP-generated frame/config data. It maps a frame into one or two processing paths, initializes component contexts, configures mutex/mux/sub-frame operations, submits CMDQ packets through mailbox channels, and releases clocks/mutexes on callback.

## Important APIs/Data Structures
Exports `mdp_cmdq_send()`. Key local structures are `struct mdp_path` and `struct mdp_cmdq_cmd`. It uses `struct mdp_cmdq_param`, `struct img_config`, `struct img_ipi_frameparam`, `struct mdp_pipe_info`, `struct mdp_comp_ctx`, CMDQ packets, mailbox callbacks, and MDP mutex objects.

## Control Flow
`mdp_cmdq_send()` decides post-processing count from stream type, prepares each packet with `mdp_cmdq_prepare()`, enables clocks, syncs the packet for device access, sends mailbox messages, and marks transmission done. Preparation validates config offset bounds, creates a packet, initializes path component contexts, prepares the proper mutex, runs `mdp_path_config()`, appends EOC/jump, and stores copied component metadata for callback cleanup. Path config initializes components, applies frame config, iterates sub-frames for mutex require, mux writes, reverse-order sub-frame config, mutex enable/SOF wait, component EOF waits, advance callbacks, and mux disable. Callback queues auto-release work, which unprepares mutexes, turns clocks off, finishes M2M jobs or user callbacks, wakes waiters, and frees packet state.

## Dependencies
Depends on mailbox/CMDQ APIs, MediaTek mutex/mmsys infrastructure through included MDP headers, `mtk-img-ipi.h`, platform config helpers, component ops, and M2M finish hooks.

## Integration Points
Called by MDP3 M2M/core paths after SCP has produced config data. It delegates block-specific register writes to `mdp_comp_ops` from `mtk-mdp3-comp.c` and uses `mdp_cfg_data.c` pipe/mutex tables.

## Risks
The config-offset bounds check protects shared-memory access; mistakes here are serious. Error paths after partial clock enable only disable prior entries by loop index and require careful review. Dummy/output-disabled components must be skipped consistently or mutex/event waits can hang. `mdp_cfg_comp_is_dummy()` is called with firmware inner IDs and must resolve safely.

## Test/Build Signals
Signals include successful CMDQ packet creation/submission, mailbox callback execution, clock/mutex balance, single and dual post-processing jobs, disabled-output sub-frames, and timeout/error handling when a component event never arrives.
