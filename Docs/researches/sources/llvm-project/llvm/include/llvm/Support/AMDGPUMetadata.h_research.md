# Research: sources/llvm-project/llvm/include/llvm/Support/AMDGPUMetadata.h

Source group: `group-006230-19dfafd197bb`
Grouped report: `Docs/researches/groups/group-006230-19dfafd197bb_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/AMDGPUMetadata.h`
Purpose: schema and serialization API for AMDGPU HSA and PAL metadata.

Important symbols/configuration: large nested namespace structure under `llvm::AMDGPU::HSAMD` defines version constants, assembler directives, enums for access/address/value kinds, and in-memory `Metadata` structs for kernel attributes, arguments, code properties, debug properties, kernels, and top-level metadata. It also declares `fromString`/`toString`. `PALMD` defines assembler directives and numeric metadata keys.

Dependencies: `StringRef`, `Compiler.h`, STL containers, `system_error`.

Integration role: canonical metadata model used by AMDGPU frontend/backend/object emission and parsing code. This is ABI-relevant because these structs describe emitted metadata content and required/optional fields.

Risks: many fields are marked required/optional only in comments, so validation must happen elsewhere. Some deprecated concepts remain (`ValueType`) for compatibility. `CodeProps::Metadata::notEmpty()` always returns `true`, so `empty()` is always `false`; that is intentional per required fields, but easy to misread.

Study notes: treat this as a wire-format schema header. The nested `Key` constants are useful for matching YAML/msgpack/textual serializers.
