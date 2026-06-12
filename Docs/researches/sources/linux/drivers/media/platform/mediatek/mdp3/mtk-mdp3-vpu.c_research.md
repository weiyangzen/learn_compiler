# Research: sources/linux/drivers/media/platform/mediatek/mdp3/mtk-mdp3-vpu.c

## Purpose
Implements the MDP3 bridge to MediaTek SCP/VPU firmware. It registers SCP IPI callbacks, performs firmware initialization/deinitialization handshakes, allocates shared DMA buffers for parameters/work/config, and sends per-frame planning requests.

## Important APIs/Data Structures
Public functions are `mdp_vpu_shared_mem_free`, `mdp_vpu_register`, `mdp_vpu_unregister`, `mdp_vpu_dev_init`, `mdp_vpu_dev_deinit`, and `mdp_vpu_process`. Internal helpers include `vpu_to_mdp`, `mdp_vpu_shared_mem_alloc`, IPI ack handlers, and `mdp_vpu_sendmsg`.

## Control Flow
The first init message asks firmware for the required work-buffer size. The driver aligns work, param, and config sizes, allocates write-combined DMA buffers, then sends a second init message with work-buffer address and size. Per frame, `mdp_vpu_process` clears shared buffers, fills `self_data`, `config_data`, and `drv_data`, copies the frameparam into the shared param buffer, sends `SCP_IPI_MDP_FRAME`, and waits for a completion set by the frame ack handler.

## Dependencies
Uses Linux remoteproc, MediaTek SCP IPI APIs, DMA allocation, completions, mutexes, MDP3 core, and `mtk-img-ipi.h` frame/config structures. It relies on `struct mdp_dev` ownership through `container_of`.

## Integration Points
`mtk-mdp3-core.c` boots remoteproc, registers/unregisters IPI handlers, and calls init/deinit via reference counting. `mtk-mdp3-m2m.c` calls `mdp_vpu_process` before CMDQ submission and then uses `vpu.config` as command configuration.

## Risks
Timeouts are fixed at 500 ms after IPI send and become `-ETIME`. Status values are firmware-originated and only some init statuses are translated. Shared memory is reused per request under `vpu->lock`; callers must avoid concurrent mutation. DMA free depends on valid SCP device and stored sizes/addresses.

## Test/Build Signals
Runtime signals include successful SCP IPI registration, two-phase init completion, nonzero aligned work size, valid DMA addresses in debug logs, and frame ack status zero. Failure signals are IPI send errors, timeout, VPU failure state, and memory allocation failures.
