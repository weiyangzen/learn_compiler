# Research: sources/libunwind/src/ia64/Ginstall_cursor.S

## Purpose
- This assembly file is the IA-64 low-level context restoration engine that actually resumes execution from a prepared libunwind cursor.
- It is the backend mechanism behind `unw_resume()` on Linux and knows how to restore preserved state, the register backing store, and signal-frame state when needed.

## Important APIs/Data Structures
- The exported symbol is `ia64_install_cursor`, mapped to `_Uia64_install_cursor` or `_ULia64_install_cursor` depending on build mode.
- Its arguments are the cursor pointer, a primary UNaT value, an `extra` register block, the new `bspstore`, dirty-partition size and buffer, and a dirty RNaT value.
- The file consumes generated cursor-offset headers (`Gcursor_i.h` or `Lcursor_i.h`) plus `ucontext_i.h` constants for signal-frame layout.

## Control Flow
- The routine first restores preserved floating-point state and key integer locations from memory addresses stored inside the cursor, then reconstructs branch, application, predicate, and stack state.
- It places the RSE into lazy mode, optionally loads a copied dirty partition back into the backing store, and distinguishes normal returns from signal returns by testing `sigcontext_addr`.
- Normal frames return through `br.ret` after restoring `ar.pfs`, `ar.unat`, `rp`, `sp`, and scratch exception arguments; signal frames restore extra FP state and finish with the Linux `sigreturn` syscall.

## Dependencies
- The file depends on `ucontext_i.h`, generated cursor-offset headers, Linux syscall numbering for `sigreturn`, and IA-64 register-stack semantics such as `loadrs`, `ar.bspstore`, and `ar.rnat`.
- It assumes the C resume path has already assembled a correct `extra` block and dirty-partition image for whichever resume mode is being used.

## Integration Points
- This is the terminal step of local resume in `Gresume.c`; all higher-level cursor and unwind logic exists partly to prepare the state consumed here.
- The generated offset headers tie the assembly directly to `struct cursor`, so changes to cursor layout have to be propagated through the generator pipeline before this code remains valid.

## Risks
- The file is extremely sensitive to cursor layout, RSE invariants, and signal-frame conventions. A small offset or ordering mistake would cause control to jump with corrupted architectural state.
- It is also one of the least forgiving places to debug because failures occur during resume rather than during read-only inspection or stepping.

## Test/Build Signals
- The build signal is successful assembly against the generated cursor-offset header and the correct local or global symbol name selection.
- The runtime signal is stronger: a resumed frame must continue correctly, and signal-interrupted frames must successfully return through `sigreturn` instead of crashing or looping.
