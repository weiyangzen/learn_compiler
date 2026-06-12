# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hwss/dcn10/dcn10_hwseq.h

## Purpose
This header exposes the DCN1.0 hardware sequencer API used by constructor tables and later DCN implementations. It declares the baseline operations for hardware initialization, pipe/plane programming, stream timing, color, cursor, bandwidth, power gating, synchronization, debug logging, and selected DCE110-compatible services.

## Important APIs/Data Structures
The declarations center on `struct dc`, `struct dc_state`, `struct pipe_ctx`, `struct dc_stream_state`, `struct dc_plane_state`, `struct dce_hwseq`, and resource block types such as `struct dpp`, `struct hubp`, `struct resource_pool`, and `struct dchub_init_data`. Important exported functions include `dcn10_hw_sequencer_construct()`, `dcn10_init_hw()`, `dcn10_init_pipes()`, `dcn10_power_down_on_boot()`, `dcn10_enable_stream_timing()`, `dcn10_program_pipe()`, `dcn10_update_dchub()`, `dcn10_update_plane_addr()`, `dcn10_update_mpcc()`, `dcn10_disable_plane()`, `dcn10_plane_atomic_disconnect()`, `dcn10_plane_atomic_power_down()`, `dcn10_prepare_bandwidth()`, `dcn10_optimize_bandwidth()`, `dcn10_pipe_control_lock()`, `dcn10_cursor_lock()`, color transfer/csc helpers, timing sync helpers, cursor helpers, clock getters/setters, and diagnostics.

## Control Flow
The header does not implement behavior, but it defines the callable surface that `dcn10_init.c` installs into public and private sequencer vtables. Public `dc->hwss` operations cover commit-facing services such as stream enable/blanking, plane disable, bandwidth, cursor, clocks, and debug logging. Private `dc->hwseq->funcs` operations cover lower-level sequencing such as `init_pipes`, `program_pipe`, `update_mpcc`, transfer functions, stream timing, plane power gating, and hardware workaround verification.

## Dependencies
It includes `core_types.h` and `hw_sequencer_private.h`, so consumers receive Display Core state types and private hardware sequencer function-table definitions. It also forward-declares `struct dc`; other parameter types are provided transitively by the included headers.

## Integration Points
`dcn10_init.c` is the direct consumer that maps these functions into the DCN10 hardware sequencer tables. `dcn20_hwseq.c` includes the sibling DCN20 header but reuses several DCN10 services declared here through shared construction paths and inherited vtable slots. Higher resource and commit logic interacts with these declarations through `dc->hwss` and `dc->hwseq->funcs` rather than by calling most helpers directly.

## Risks
Because this header is a broad ABI inside the display driver, signature drift must be coordinated with constructor tables and any DCN generation that reuses a DCN10 symbol. Several declarations expose DCE110-prefixed helpers alongside DCN10 helpers, so callers must know which generation owns the actual behavior. The large API surface makes partial updates risky: adding a parameter or changing semantics in the implementation can silently desynchronize function-table assignments.

## Test/Build Signals
Build success requires every declared non-static function to match its implementation and every constructor assignment to type-check. Useful runtime signals come indirectly from successful mode set, plane enable/disable, bandwidth update, cursor movement, color programming, stream blank/unblank, and debug logging paths that dispatch through these declarations.
