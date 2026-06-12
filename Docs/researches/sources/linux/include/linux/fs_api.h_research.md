# Research: sources/linux/include/linux/fs_api.h

## Purpose
`fs_api.h` is a compatibility or aggregation header that simply includes `linux/fs.h`.

## Important APIs/Data Structures
The file declares no new symbols. Its effective API surface is whatever `linux/fs.h` exports to includers that use this wrapper.

## Control Flow
There is no runtime control flow. Inclusion redirects compilation to the broader filesystem API header.

## Dependencies
The only dependency is `#include <linux/fs.h>`.

## Integration Points
Any source including `linux/fs_api.h` gets VFS declarations through `linux/fs.h`. This can help preserve an include name while centralizing definitions elsewhere.

## Risks
Because it adds no include guard or declarations of its own, duplicate inclusion relies on `linux/fs.h` guards. The main risk is obscured dependency ownership: users may appear to need `fs_api.h` but actually rely on broad `fs.h` contents.

## Test/Build Signals
Build success of includers is the primary signal. Include dependency tools should show this header as a thin wrapper with no independent runtime behavior.
