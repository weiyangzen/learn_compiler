# Research: sources/linux/include/linux/llist_api.h

## Purpose
Acts as a compatibility or convenience include for the lockless list API.

## Important APIs/Data Structures
This file defines no new structures, constants, or functions. It only includes `<linux/llist.h>`, thereby re-exporting `struct llist_head`, `struct llist_node`, and the llist API.

## Control Flow
There is no local control flow. Any behavior comes entirely from `llist.h` after inclusion.

## Dependencies
The sole dependency is `linux/llist.h`.

## Integration Points
Code including `llist_api.h` receives the same declarations as direct inclusion of `llist.h`. This can support source compatibility for callers expecting an API-named wrapper.

## Risks
Because this file is only one include, any assumptions about separate API boundaries would be wrong. Changes to `llist.h` immediately affect users of this header.

## Test/Build Signals
The build signal is successful transitive inclusion of `linux/llist.h`. No independent runtime test target exists for this wrapper.
