# Research: sources/linux/tools/testing/selftests/livepatch/test_modules/test_klp_state3.c

## Purpose
Defines a third cumulative state livepatch by reusing the `test_klp_state2.c` implementation.

## Important APIs/Data Structures
Contains a single include of `test_klp_state2.c`, so it inherits that file's state IDs, callbacks, and patch definition under this module's build identity.

## Control Flow
Compilation in this module unit builds the same init/exit and state migration behavior as state2.

## Dependencies
Depends directly on `test_klp_state2.c` and its livepatch state dependencies.

## Integration Points
Used by `test-state.sh` to simulate another compatible cumulative livepatch version.

## Risks
Including a `.c` file couples the modules tightly; changes to state2 immediately affect state3.

## Test/Build Signals
Build creates a distinct `test_klp_state3.ko`; runtime logs mirror the state2 implementation with the state3 module name.
