# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/gr/fuc/hubgf117.fuc3.h

## Purpose

This header embeds the GF117 hub falcon fuc3 firmware image. It provides the global graphics hub firmware that coordinates channel context switching, hub MMIO context transfer, GPC initialization/barriers, and interrupt handling for the GF117 family.

## Important APIs/data structures

- `gf117_grhub_data[]` contains fixed fields for hub MMIO-list pointers, `gpc_count`, `rop_count`, `cmd_queue`, `ctx_current`, channel data/MMIO address storage, transfer data, and `hub_mmio_list_base`.
- `gf117_grhub_code[]` contains the executable firmware words.
- Labelled routines include queue/MMIO/wait helpers, MMIO context sizing/transfer, strand helpers, `init`, `init_gpc`, `init_gpc_wait`, `main`, context-switch labels, `ih`, `ctx_4160s`, `ctx_4160s_wait`, `ctx_4160c`, `ctx_4170s`, `ctx_4170w`, `ctx_redswitch`, `ctx_mem`, `ctx_load`, `ctx_chan`, `ctx_mmio_exec`, and `ctx_xfer`.

## Control flow

After helper routines, initialization sets hub state and coordinates GPC startup. The `main` loop decides whether there is a context switch, channel context work, or context save to perform. Interrupt handling separates FIFO, context-switch, firmware-method, and other cases. Context load/save paths wait on memory and MMIO handshakes, execute channel MMIO lists, run transfer pre/post logic, and return to the main loop through completion labels.

## Dependencies

The header assumes `uint32_t` is available and has no local includes. Runtime dependencies are GF117 hub falcon ISA/register behavior, compatible GPC firmware, host-filled data fields, and channel context memory set up by the driver.

## Integration points

The `gf117_` prefix is used for chip-specific firmware selection. The data-segment field offsets are integration contracts with host code and the GPC firmware. The hub image must remain synchronized with the matching GPC image because queues, barriers, and context-transfer phases are shared protocols.

## Risks

The blob is nearly identical to the GF100 hub image except for symbol prefix in this listed subset, so the main risk is accidental symbol mismatch or duplicate inclusion rather than visible source-level logic. The machine-code words still require exact preservation. The no-include-guard style also means it must be included only in controlled contexts.

## Test/build signals

Build signal is successful compilation of the Nouveau firmware table using this header. Runtime signal is GF117 GR firmware boot, hub/GPC initialization, working channel switches, and no context-switch interrupt storms or timeouts. I did not run a kernel build for this research pass.
