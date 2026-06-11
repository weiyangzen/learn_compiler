# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/ChrootChecker.cpp

Source group: `group-004991-f297eea81c58`
Grouped report: `Docs/researches/groups/group-004991-f297eea81c58_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/ChrootChecker.cpp`
- Purpose: path-sensitive checker for CERT POS05-C style misuse of `chroot`, specifically failing to call `chdir("/")` immediately after a successful `chroot`.
- Important symbols: `ChrootKind` state machine (`NO_CHROOT`, `ROOT_CHANGED`, `ROOT_CHANGE_FAILED`, `JAIL_ENTERED`); `REGISTER_TRAIT_WITH_PROGRAMSTATE(ChrootState, ChrootKind)`; `CallDescription` objects for `chroot` and `chdir`; `ChrootInvocationVisitor` adds path notes.
- Dependencies: relies on `eval::Call` to model `chroot/chdir` return/state effects and `check::PreCall` to diagnose subsequent calls. Uses `CallEvent`, `ProgramState`, and bug-report visitor machinery.
- Integration role: simulates both `chroot` success and failure by binding return values `0` and `-1`, then warns if analysis reaches another call while state is `ROOT_CHANGED`.
- Risks: only recognizes literal `"/"` through `StringRegion`; any equivalent path held in variables is missed. It diagnoses on “any other call” rather than proving a jailbreak, so it is policy-oriented and can over-warn. State is coarse and process-global from analyzer perspective.
- Study notes: nice minimal example of checker-local state transitions and visitor-based path annotation; `matchesAny(Call, Chroot, Chdir)` is the suppression point for allowed follow-up calls.
