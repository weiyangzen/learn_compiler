# Research: sources/linux/drivers/clk/clk-fixed-mmio.c

## Purpose
Implements a simple DT-described fixed-rate clock whose frequency is read once from a memory-mapped register.

## Important APIs/data structures
- `fixed_mmio_clk_setup()` performs the entire register read, clock registration, and OF provider setup.
- It reuses the generic fixed-rate registration helpers from `clk-fixed-rate.c`.

## Control flow
- The setup path maps the first resource with `of_iomap()`, reads one 32-bit frequency value, unmaps it, resolves the optional output name, registers a fixed-rate clock, and adds an OF provider.
- `CLK_OF_DECLARE` handles the early-boot path; a normal platform driver probe exists only as fallback when early setup did not run.
- Remove tears down the provider and unregisters the fixed-rate clock.

## Dependencies
- MMIO mapping through OF helpers.
- Generic fixed-rate clock registration.
- OF provider support and platform-driver plumbing.

## Integration points
- Matches `compatible = "fixed-mmio-clock"`.
- Exposes a single clock to DT consumers.

## Risks
- The frequency is sampled exactly once and assumed immutable thereafter.
- The driver trusts the register content directly; there is no range checking or endianness negotiation beyond normal `readl()`.
- If early setup succeeds, the platform probe never runs, so debugging must consider both code paths.

## Test/build signals
- No dedicated tests are present.
- Build/runtime signals are the OF declaration, module platform driver, and successful provider registration.
