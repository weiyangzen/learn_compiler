# Research: sources/llvm-project/llvm/lib/CodeGen/GlobalISel/GISelChangeObserver.cpp

Source group: `group-006279-618b9a68a397`
Grouped report: `Docs/researches/groups/group-006279-618b9a68a397_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/GlobalISel/GISelChangeObserver.cpp`
- Purpose: implements observer plumbing used to notify GlobalISel clients about instruction/register mutations, plus RAII helpers for temporary installation.
- Important symbols: `GISelChangeObserver::changingAllUsesOfReg`, `finishedChangingAllUsesOfReg`, `RAIIDelegateInstaller`, `RAIIMFObserverInstaller`, `RAIITemporaryObserverInstaller`.
- Dependencies/configuration: depends on `MachineRegisterInfo` use iteration and `MachineFunction` delegate/observer hooks.
- Integration role: infrastructure layer for combines and rewrites that need deterministic pre/post mutation callbacks, especially bulk register replacement where every user must be marked changed.
- Risks/study notes: `changingAllUsesOfReg` snapshots user instructions into `ChangingAllUsesOfReg`, so callers must always pair it with `finishedChangingAllUsesOfReg`; RAII installers assume exclusive ownership over the relevant observer/delegate slot during lifetime, so nesting/order matters.
