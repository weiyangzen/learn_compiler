# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/gsp.c

## Purpose
Implements the r535 Nouveau GSP-RM lifecycle: firmware staging, LibOS argument/log setup, shared command/status queues, static-info discovery, interrupt routing, registry/system-info RPCs, suspend/resume metadata, and teardown for GSP-backed GPUs.

## Important APIs/data structures
Exports `r535_gsp` as `struct nvkm_rm_api_gsp` with `set_rmargs`, `set_system_info`, `get_static_info`, `xlat_mc_engine_idx`, `drop_send_user_shared_data`, and `sr_data_size`. Local structures include `registry_list_entry`, `rpc_ucode_libos_print_v1e_08`, and retained-debugfs `r535_gsp_log`. It consumes ABI payloads from `nvrm/gsp.h`, `nvrm/event.h`, `nvrm/fifo.h`, `nvrm/rpcfn.h`, and `nvrm/msgfn.h`.

## Control flow
`r535_gsp_oneinit()` loads `.fwimage` and signature sections from the RM ELF, builds radix3 mappings, registers message notifications, constructs boot firmware state, initializes LibOS buffers, sends system info, and sends registry entries. `r535_gsp_init()` waits for `GSP_INIT_DONE`, marks GSP running, resumes if needed, or performs post-init static-info/interrupt setup. `r535_gsp_fini()` builds suspend/resume metadata when suspending, invokes FBSR suspend, sends unloading-driver RPC, then waits for firmware shutdown.

## Dependencies
Depends on Nouveau firmware, falcon, PCI, timer, VFN interrupt, FIFO, SEC2, debugfs, ACPI, scatter-gather DMA, and RM RPC helpers. Firmware ABI details come from the r535 `nvrm` headers in this directory.

## Integration points
Registers asynchronous handlers for CPU sequencer, RM events, RC-triggered FIFO errors, MMU faults, OS error logs, UCODE LibOS prints, and dropped/ignored message functions. Populates `gsp->internal` RM objects from static-info handles and exposes GSP-RM log blobs under debugfs when enabled.

## Risks
The file is ABI- and firmware-sensitive: queue sizes, structure layout, radix3 table construction, and ACPI payloads must match GSP-RM expectations. Interrupt table size is bounded by `gsp->intr`. The memory destructor currently contains two identical `dma_free_coherent()` calls in the listed source, which is a high-risk double-free signal if this is not an intentional local artifact. Suspend flow has a Turing-specific delay workaround.

## Test/build signals
Build requires the r535 RM API objects and relevant `CONFIG_DEBUG_FS`, `CONFIG_ACPI`, and `CONFIG_X86` conditionals. Runtime signals include successful `GSP_INIT_DONE`, populated FB/GPC/TPC/static info, created debugfs logs, registered interrupt vectors, and clean suspend/resume through `rmapi->fbsr`.
