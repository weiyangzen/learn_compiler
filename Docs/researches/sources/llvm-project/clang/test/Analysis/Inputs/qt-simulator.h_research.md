# Research: sources/llvm-project/clang/test/Analysis/Inputs/qt-simulator.h

Source group: `group-005034-1e2ff6045271`
Grouped report: `Docs/researches/groups/group-005034-1e2ff6045271_research.md`

## `sources/llvm-project/clang/test/Analysis/Inputs/qt-simulator.h`
Purpose: fake Qt system header for analyzer tests that need signal/slot, event, and timer APIs without full Qt.  
Key symbols/deps: `QObject::connectImpl`, `QCoreApplication::postEvent`, `QTimer::singleShotImpl`, `QMetaObject::Connection`; used as external API surface for modeling rather than runtime behavior.
