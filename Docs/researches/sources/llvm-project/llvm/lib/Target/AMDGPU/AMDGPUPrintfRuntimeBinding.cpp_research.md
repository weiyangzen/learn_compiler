# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUPrintfRuntimeBinding.cpp

Source group: `group-006439-1da394222029`
Grouped report: `Docs/researches/groups/group-006439-1da394222029_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUPrintfRuntimeBinding.cpp`
Purpose: lowers GPU-side `printf` calls into writes to a runtime-managed printf buffer plus metadata describing format strings and packed argument layout.

Important symbols/configuration:
- Legacy/new PM module pass wrappers share `AMDGPUPrintfRuntimeBindingImpl`.
- `run` first validates that module `printf` is a declaration with the expected AMDGPU-compatible signature and skips OpenMP modules.
- `getConversionSpecifiers` extracts relevant format specifiers to decide argument packing, especially `%s` vs pointer cases.
- `lowerPrintfForGpu`:
  - records format metadata in named metadata `llvm.printf.fmts` using a unique ID and serialized arg sizes/string
  - inserts `__printf_alloc(size)` call
  - splits CFG and guards buffer writes on allocation success
  - writes unique format ID, then packed argument payloads into the buffer
  - replaces original `printf` result with success/failure integer and finally erases original calls.

Dependencies/integration:
- Uses IRBuilder, dominator/split-block utilities, constant-string analysis, data extraction, AMDGPU address-space checks, and backend-consumed metadata conventions.
- Relies on a runtime symbol `__printf_alloc`.

Risks:
- Format string must be trivially resolvable constant global; otherwise it diagnoses unsupported cases and leaves them alone.
- Argument packing is heuristic and format-aware but incomplete; comments explicitly say not all format chars are collected.
- `%s` handling inlines literal string bytes or `"???"` for non-literals, which is a lossy fallback.
- IR surgery is substantial: inserts control flow, bitcasts, stores, and mutates call operands for width extension.

Study notes:
- This pass is front half of a larger ABI contract: metadata and buffer layout must match later backend/runtime consumers.
- Watch the special-case sizing for `%f` and for sub-dword arguments widened to 32 bits for buffer storage.
