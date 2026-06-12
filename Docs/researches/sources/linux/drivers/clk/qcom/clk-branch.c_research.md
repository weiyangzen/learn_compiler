# Research: sources/linux/drivers/clk/qcom/clk-branch.c

## Purpose
- Implements gated branch clocks used throughout Qualcomm clock controllers.
- Provides several gating styles: standard halt-bit checking, branch2/NOC-FSM style checking, memory-associated branches, always-on variants, and prepare/unprepare variants.

## Important APIs/Data Structures
- `clk_branch_wait()` is the core polling/delay helper that interprets halt-check policy and optional voted-clock behavior.
- `clk_branch_toggle()` wraps generic regmap enable/disable helpers with post-write halt validation.
- Exported ops tables include `clk_branch_ops`, `clk_branch2_ops`, `clk_branch2_mem_ops`, `clk_branch2_aon_ops`, `clk_branch_simple_ops`, and `clk_branch2_prepare_ops`.
- `struct clk_branch` and `struct clk_mem_branch` come from `clk-branch.h` and carry the hardware register locations and policy bits.

## Control Flow
- Enable paths call `clk_enable_regmap()`, then wait until the branch is considered active according to the selected halt-check routine.
- Disable paths clear the enable bit and either poll, delay, or skip status checking depending on branch policy.
- `clk_branch2_check_halt()` treats `CBCR_CLK_OFF` and NOC FSM fields as the authoritative state for newer branch hardware.
- Memory branch enable first toggles the memory gate, polls for the memory acknowledgment bit, then enables the actual branch clock.

## Dependencies
- Uses regmap read/modify/write operations and polling helpers.
- Reuses generic regmap-backed enable helpers from `clk-regmap.c`.
- Depends on structure and constants from `clk-branch.h`.
- Requires Linux clock provider APIs for the exported `clk_ops`.

## Integration Points
- SoC-specific clock-controller drivers assign one of the exported ops tables to each branch clock according to the underlying CBCR semantics.
- Memory branches integrate clock gating with memory retention or memory-core/peripheral enable state before exposing a usable downstream clock.
- Always-on and prepare variants let controller drivers fit branch hardware into different CCF lifecycle hooks without reimplementing the register logic.

## Risks
- Halt-check behavior is policy-driven; a wrong `halt_check` setting can make enable succeed too early, fail spuriously, or skip verification entirely.
- Hardware clock gating mode intentionally bypasses halt polling, so software loses some visibility into real branch state.
- Memory branch sequencing assumes the memory ack bit is authoritative; a bad mask or inverted logic would block the clock or warn constantly.

## Test/Build Signals
- Shared symbol exports imply broad reuse across QCOM clock drivers.
- No self-tests exist here; practical validation comes from branch clocks enabling without timeout warnings and from dependent peripherals leaving reset successfully.
- Build success also depends on `clk-regmap` helpers resolving and on correct struct initialization in controller drivers.
