# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPULibFunc.h

Source group: `group-006437-b75d5ce81609`
Grouped report: `Docs/researches/groups/group-006437-b75d5ce81609_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPULibFunc.h`

- Purpose: public type system and API for AMDGPU library functions, including function IDs, type/pointer encodings, mangled vs unmangled representations, and lookup/creation helpers.
- Important symbols: `AMDGPULibFuncBase::EFuncId` is the master function catalog; `ENamePrefix` models `native_`/`half_`; `EType` and `EPtrKind` encode argument kinds; `Param` stores one argument descriptor; `AMDGPULibFuncImpl` is the abstract base with `AMDGPUMangledLibFunc` and `AMDGPUUnmangledLibFunc`; `AMDGPULibFunc` is the owning wrapper.
- Configuration/invariants: comments explicitly require `EFuncId` values to remain contiguous and in sync with mangling tables; pointer address spaces are encoded as `AS + 1` in `EPtrKind`; `allowsImplicitVectorSplat` currently permits only a few argument patterns such as `ldexp`, `fmin`, and `fmax`.
- Dependencies: lightweight interface on top of LLVM IR forward declarations and `StringRef`; implementation details live in the `.cpp`.
- Integration role: this header is effectively an ABI/semantic schema for AMDGPU/OpenCL libcalls used by simplification, name parsing, declaration insertion, and signature validation.
- Risks/study notes: ordering constraints are the main maintenance hazard. The “lead parameter” concept is central: many mangled forms infer all parameter types from one or two lead descriptors, so most later logic assumes those leads are correct.
