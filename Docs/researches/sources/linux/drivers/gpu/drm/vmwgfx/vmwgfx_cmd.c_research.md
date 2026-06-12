# Research: sources/linux/drivers/gpu/drm/vmwgfx/vmwgfx_cmd.c

## Purpose
`vmwgfx_cmd.c` implements command submission support over either the legacy SVGA FIFO or the newer command-buffer manager. It also probes 3D/FIFO capabilities, sends fences, flushes commands, and emits dummy query commands used as query barriers.

## Important APIs/Data Structures
- `vmw_supports_3d()`, `vmw_fifo_have_pitchlock()`, and `vmw_cmd_supported()` report device capability.
- `vmw_fifo_create()` and `vmw_fifo_destroy()` initialize and tear down the legacy FIFO state.
- `vmw_cmd_ctx_reserve()`, `vmw_cmd_commit()`, `vmw_cmd_commit_flush()`, and `vmw_cmd_flush()` abstract over command buffers versus local FIFO.
- `vmw_cmd_send_fence()` emits or emulates fence markers.
- `vmw_cmd_emit_dummy_query()` selects legacy or guest-backed dummy query commands.

## Control Flow
FIFO creation programs FIFO min/max/next/stop registers, marks config done, and records FIFO capabilities. Local FIFO reservation locks the FIFO mutex, checks wraparound and space, waits for FIFO progress when full, and either returns direct FIFO memory or a static/dynamic bounce buffer. Commit copies bounce-buffer data if needed, advances `SVGA_FIFO_NEXT_CMD`, clears reserved bytes, pings the host, and unlocks. If a command-buffer manager exists, reservation and commit are delegated to `vmw_cmdbuf_*`.

## Dependencies
The file depends on vmwgfx BO, driver, and devcap headers, SVGA register/FIFO constants, TTM placement for query BO addressing, wait queues, signals, vmalloc, memory barriers, and vmwgfx fence/query helpers.

## Integration Points
Most vmwgfx modules reserve command space through macros that land in `vmw_cmd_ctx_reserve()` and commit through `vmw_cmd_commit()`. `vmwgfx_binding.c`, `vmwgfx_context.c`, and `vmwgfx_cotable.c` all rely on this abstraction. Fence emission integrates with the fence manager and IRQ fallback wait paths.

## Risks
FIFO wraparound and reserved-size handling are sensitive to byte alignment and register ordering; barriers are required. `vmw_cmd_ctx_reserve()` refuses context-specific commands unless command buffers are allocated, so DX paths need `dev_priv->cman`. Timeout paths report `-EBUSY` for likely device lockup. Dummy query emission assumes `dummy_query_bo` is initialized, reserved or pinned, and in the expected memory type.

## Test/Build Signals
Tests should exercise devices with FIFO only, command buffers, no 3D, GB objects without MOB, and no hardware fences. Build signals include availability of SVGA capability constants and command-buffer APIs. Runtime logs include FIFO geometry info, FIFO lockup errors, and dummy query reservation failures.
