# Research: sources/llvm-project/clang/lib/Driver/CreateInvocationFromArgs.cpp

Source group: `group-004898-e826acc9f9c2`
Grouped report: `Docs/researches/groups/group-004898-e826acc9f9c2_research.md`

## `sources/llvm-project/clang/lib/Driver/CreateInvocationFromArgs.cpp`
- Purpose: Converts driver-style argv into a `CompilerInvocation`.
- Important symbols/config: `createInvocation` creates diagnostics if needed, injects `-fsyntax-only` before `--`, builds a `driver::Driver`, disables input existence checks, optionally probes precompiled artifacts, builds a `Compilation`, handles `-fdriver-only` and `-###`, then extracts the first clang job’s cc1 args.
- Dependencies: Driver, `Compilation`, `Command`, frontend diagnostic creation, LLVM VFS and host target APIs.
- Integration role: Common helper for tooling and APIs that want driver argument semantics but only need a `CompilerInvocation` for the clang frontend.
- Risks: Multi-job compilations are only accepted when recognized as offload or when `RecoverOnError` is enabled; the “pick first clang job” policy is explicit and can be wrong for callers that need a non-default offload leg.
- Study notes: The forced `-fsyntax-only` insertion is the key behavior change versus invoking the full driver directly.
