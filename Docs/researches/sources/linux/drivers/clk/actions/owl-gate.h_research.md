# Research: sources/linux/drivers/clk/actions/owl-gate.h

## Purpose
Declares the Owl gate clock metadata, wrapper object, and static constructor macros for parented and parentless gate clocks.

## Important APIs/Data Structures
- `struct owl_gate_hw`: register offset, bit index, gate flags.
- `struct owl_gate`: embeds `owl_gate_hw` and `owl_clk_common`.
- Macros: `OWL_GATE_HW`, `OWL_GATE`, `OWL_GATE_NO_PARENT`.
- Helpers: `hw_to_owl_gate()`, `owl_gate_set()`, `owl_gate_clk_is_enabled()`, `owl_gate_ops`.

## Control Flow
SoC files use `OWL_GATE` or `OWL_GATE_NO_PARENT` to define statically initialized gate clocks. At probe time the common regmap pointer is filled in, and runtime operations use the metadata fields declared here.

## Dependencies
- Includes `owl-common.h`.
- Depends on `owl-gate.c` for operation implementations.
- Uses generic clock init macros from the common clock framework.

## Integration Points
- Referenced both by SoC files and by `owl-composite.h`.
- Parentless gates are important for clocks that represent local enables without a modeled upstream source, such as some USB or display-related gates in newer SoCs.

## Risks
- Trailing macro backslashes and initializer style make the constructors sensitive to formatting mistakes if modified.
- Parentless gate modeling can obscure real hardware dependencies from CCF if overused.
- No explicit validation exists for `bit_idx` or register offsets.

## Test/Build Signals
- Build signal is successful macro use across all Owl SoC files.
- Runtime signal is correct mapping from declared gate metadata to actual CMU bit toggles.
