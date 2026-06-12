# Research: sources/linux/arch/xtensa/kernel/vmlinux.lds.S

**Purpose**
Defines the Xtensa kernel linker script layout, with special handling for vector placement, exception text, XIP text, init sections, and load offsets.

**Important APIs/Data Structures**
- Top-level `ENTRY(_start)` and vector-placement macros `SECTION_VECTOR4`, `SECTION_VECTOR2`, and `RELOCATE_ENTRY`.
- Configuration macro `MERGED_VECTORS` and section ordering markers such as `LAST`.

**Control Flow**
The linker script arranges normal kernel text/data plus Xtensa-specific exception/vector sections, optionally merges vectors depending on configured addresses, preserves relocation/linkage symbols for reservation code, and computes load offsets for architectures that need special placement. It acts as the contract between assembly vector labels and the boot code that reserves or maps them.

**Dependencies**
- Generic vmlinux linker helpers from `asm-generic/vmlinux.lds.h`.
- Xtensa page/thread/core/vector definitions and the set of section names emitted by assembly sources.

**Integration Points**
- Consumed by the linker, then by `kernel/setup.c` reservation code via symbols like `_UserExceptionVector_text_start`.
- Must stay synchronized with `vectors.S`, XIP support, and reset/vector address configs.

**Risks**
- Linker-script drift breaks runtime in ways the compiler cannot catch: missing symbols, wrong vector alignment, or vectors placed in unreserved memory.
- The macro-heavy structure is sensitive to config combinations such as merged vectors or XIP kernels.

**Test/Build Signals**
- Build signal: the file is a pure link-time artifact; successful image link and expected symbol generation are the main checks.
- No direct runtime logging; misconfiguration shows up as early boot or exception-entry failure.
