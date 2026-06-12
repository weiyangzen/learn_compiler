# Research: sources/llvm-project/compiler-rt/lib/builtins/README.txt

## Purpose
Documents the compiler-rt builtins library as a libgcc replacement. It describes the directory convention that each support routine normally lives in its own file, points at unit tests, and lists the expected runtime helper surface by category.

## Important APIs/Data Structures
The key data model is the libgcc machine-mode typedef vocabulary such as `si_int`, `su_int`, `di_int`, `du_int`, and optional `ti_int`/`tu_int`. The document enumerates helper APIs for bit operations, integer arithmetic, trapping overflow, conversions, complex arithmetic, runtime support, PowerPC helpers, and ARM-specific VFP/EABI helper symbols.

## Control Flow
There is no executable control flow. The file moves from project overview to libgcc compatibility notes, then to categorized symbol synopses and final notes about preconditions and assumptions in `int_lib.h` and individual sources.

## Dependencies
Depends conceptually on the GCC libgcc internal ABI specification, compiler-rt `LICENSE.txt`, the `test/Unit` layout, and headers such as `int_lib.h` that define the machine-mode types used by implementations.

## Integration Points
This is the orientation document for maintainers and for anyone mapping compiler-emitted helper calls to compiler-rt source files. It frames the generic builtins and ARM-specific files in this work item as part of a libgcc-compatible ABI surface.

## Risks
The synopsis can lag implementation details because it is descriptive rather than generated. ARM VFP entries are marked undocumented/observational, so treating them as complete formal ABI documentation would be risky.

## Test/Build Signals
Signals are documentation consistency rather than object output: source additions should be reflected here when public helper coverage changes, and unit tests under `test/Unit` are identified as the expected behavioral safety net.
