# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/umsch_mm_v4_0.c

## Purpose
`umsch_mm_v4_0.c` implements the VCN 4.0-specific multimedia user-mode scheduler backend. It loads and starts UMSCH firmware, configures scheduler ring and aggregated doorbells, sends scheduler API packets for hardware resources and queue lifecycle, stops hardware, and installs version-specific function pointers.

## Important APIs/Data Structures
- `umsch_mm_v4_0_load_microcode()` allocates firmware BOs, programs MES instruction/data bases, handles PSP command-buffer execution when needed, and waits for firmware-ready status.
- `umsch_mm_v4_0_aggregated_doorbell_init()` enables four priority-level aggregated doorbells.
- `umsch_mm_v4_0_ring_start()` programs ring doorbell/base/size registers and disables the audio ring bit.
- `umsch_mm_v4_0_ring_stop()` disables UMSCH ring and doorbell state and powers down DLDO on newer VCN IP.
- `umsch_mm_v4_0_set_hw_resources()` builds `UMSCHAPI__SET_HW_RESOURCES` and waits for API fence completion.
- `umsch_mm_v4_0_add_queue()` and `remove_queue()` build scheduler API packets for queue lifecycle.
- `umsch_mm_v4_0_set_regs()` records ring read/write pointer register offsets.
- `umsch_mm_v4_0_funcs` is the `struct umsch_mm_funcs` table installed by `umsch_mm_v4_0_set_funcs()`.

## Control Flow
Microcode load allocates ucode and data buffers, optionally powers up DLDO, releases MES reset, halts and resets pipe 0, programs instruction/data cache bases and masks, sets interrupt/program-counter starts, forces IC/DC through GPUVM, invalidates and primes cache, optionally points debug GP registers at firmware log memory, unhalts and activates the pipe, optionally asks PSP to execute the generated command buffer, and waits for `regVCN_MES_MSTATUS_LO` to become `0xAAAAAAAA`. Allocation or ready-timeout failures unwind staged BOs.

Ring start enables the scheduler doorbell, opens the NBIO VCN doorbell range, programs ring base and size, zeros the software write pointer, disables the audio ring enable bit, and initializes aggregated doorbells. Scheduler API calls populate versioned API unions, set completion fence address/value, submit packets through common UMSCH helpers, and wait for the fence.

## Dependencies
The file depends on Linux firmware/module/debugfs headers, AMDGPU core structures, SOC15/VCN 4.0 register headers, `amdgpu_umsch_mm.h`, `umsch_mm_4_0_api_def.h`, PSP-aware common UMSCH helpers, NBIO doorbell setup, and VPE collaboration state.

## Integration Points
`amdgpu_umsch_mm.c` calls `umsch_mm_v4_0_set_funcs()` for supported VCN 4.0.x IP. Common UMSCH lifecycle code invokes the installed hooks for firmware init/load, ring init/start/stop, register setup, hardware resource configuration, and queue add/remove. PSP firmware loading integrates through `amdgpu_umsch_mm_psp_execute_cmd_buf()`.

## Risks
- Firmware ready polling is strict; failures after partial register programming must release BOs and leave hardware recoverable.
- Register programming differs when firmware is PSP-loaded versus directly GPU-addressed.
- DLDO power sequencing applies only to VCN IP >= 4.0.5 and must stay aligned with hardware requirements.
- API packet layouts depend on `umsch_mm_4_0_api_def.h`; mismatched firmware/API versions can hang fence queries.
- Doorbell offsets and priority-level AGDB indexes must match common UMSCH initialization.

## Test/Build Signals
- Build signal: VCN 4.0 register fields, UMSCH API unions, and common UMSCH helper symbols must resolve.
- Firmware signal: load should reach `regVCN_MES_MSTATUS_LO == 0xAAAAAAAA` without timeout.
- Ring signal: ring start should program base/size/doorbell registers and allow packet submission.
- API signal: SET_HW_RESOURCES, ADD_QUEUE, and REMOVE_QUEUE should complete their fences.
- Suspend/resume signal: ring stop/start and microcode reload should not leak ucode/data BOs.
