# Research: sources/libunwind/src/x86_64/Gregs.c

## Purpose
Implements x86_64 register access for unwind cursors, including special handling for cached exception-handler arguments.

## Important APIs/Data Structures
`tdep_access_reg()`, `tdep_access_fpreg()`, `dwarf_get()`, `dwarf_put()`, `UNW_X86_64_*` register numbers.

## Control Flow
Maps public register numbers to DWARF locations, keeps RIP synchronized with the cached IP, exposes CFA as read-only, and lets `RAX`/`RDX` come from `eh_args` when present. Floating-point access is currently unsupported and always returns `-UNW_EBADREG`.

## Dependencies
Uses register column definitions from [unwind_i.h](/home/sansha-2/Github/learn_compiler/sources/libunwind/src/x86_64/unwind_i.h).

## Integration Points
Called by generic API entry points such as `unw_get_reg()`, `unw_set_reg()`, and by `Gresume.c` while copying cursor state back into a machine context. `Lregs.c` compiles the local-only form.

## Risks
The backend intentionally exposes no FP register access, so callers that assume XMM/ST registers are available will fail. EH argument caching can also hide the real saved RAX/RDX locations if the validity mask is wrong.

## Test/Build Signals
Indirectly exercised by almost every listed backtrace/resume test because they read IP/SP or redirect control flow through register APIs.
