# Research: sources/llvm-project/libc/src/spawn/file_actions.h

## Purpose
Defines the internal linked-list representation used to store posix_spawn file actions before they are replayed in the child process.

## Important APIs/Data Structures
Key data structures are BaseSpawnFileAction with ActionType OPEN/CLOSE/DUP2 and next pointer, plus SpawnFileOpenAction, SpawnFileCloseAction, and SpawnFileDup2Action payload structs.

## Control Flow
BaseSpawnFileAction::add_action appends a newly allocated action to posix_spawn_file_actions_t::__back, or initializes __front and __back for the first action.

## Dependencies
Includes "hdr/stdint_proxy.h", "src/__support/macros/config.h", <spawn.h>; relies on spawn.h exposing posix_spawn_file_actions_t internals and mode_t.

## Integration Points
The addopen/addclose/adddup2 entrypoints allocate these structs; destroy deletes them; linux/posix_spawn.cpp reinterprets __front as this list and replays actions.

## Risks
This intentionally stores raw path pointers for open actions, so caller lifetime before spawn matters. The enum values and casts must remain consistent across alloc, destroy, and child replay.

## Test/Build Signals
The generic spawn CMake file builds this as a header library depended on by every file-action entrypoint and Linux posix_spawn.
