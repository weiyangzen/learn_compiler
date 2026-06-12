# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/falcon.c

## Purpose
Implements the generic Falcon microcontroller engine wrapper used by several Nouveau engines. It handles class enumeration, context-class binding, interrupt dispatch, firmware discovery/loading, Falcon memory upload, startup, shutdown, and engine construction.

## Important APIs and Data Structures
Key APIs are `nvkm_falcon_new_`, `nvkm_falcon_init`, `nvkm_falcon_oneinit`, `nvkm_falcon_fini`, `nvkm_falcon_intr`, and `nvkm_falcon_cclass_bind`. Important data structures are `struct nvkm_falcon`, `struct nvkm_falcon_func`, `struct nvkm_engine_func`, firmware code/data buffers, `falcon->core` memory, and the Falcon register base `falcon->addr`.

## Control Flow
One-time init reads capability registers to determine Falcon version, secret level, code limit, and data limit. Init waits for secure Falcon halt where needed, disables interrupts, uses built-in code/data if present, otherwise requests self-bootstrapping firmware or split code/data firmware, optionally copies self-boot firmware into instance memory, uploads code and data through version-specific register windows, zeros remaining data memory, starts the Falcon, enables FIFO/channel-switch interrupts, and calls an engine-specific init hook. Interrupt handling reads enabled interrupt bits, locates the active channel from the instance register, delegates engine-specific interrupt bit `0x40`, reports halted microcode, acknowledges unhandled bits, and releases the channel lock.

## Dependencies
Dependencies are `engine/falcon.h`, GPU object/memory helpers, MC interrupt state, timer waits, FIFO channel lookup, Linux firmware loading, and vmalloc/vfree. Engine-specific behavior enters through `struct nvkm_falcon_func` hooks and class lists.

## Integration Points
This generic file is reused by Falcon-backed engines such as media/security engines. It integrates with the NVKM engine framework through `nvkm_engine_ctor`, with FIFO through `nvkm_chan_get_inst`, with firmware files named from chipset and Falcon base address, and with context allocation via the `.cclass` object bind helper.

## Risks
Firmware handling has several failure paths: missing data/code files returns `-ENODEV`, allocation failure returns `-ENOMEM`, and oversized code/data returns `-EINVAL`. Secure Falcon startup timing is hardware-sensitive. External firmware buffers are freed only on poweroff suspend, so ownership of `falcon->external` and buffer pointers must stay consistent.

## Test and Build Signals
Build signals are successful compilation with firmware, timer, MC, and FIFO helpers. Runtime signals are detected Falcon limits in debug output, firmware load messages, successful startup without `ucode halted` errors, functioning engine-specific interrupts, and clean poweroff resource release.
