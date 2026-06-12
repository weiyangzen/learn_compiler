# Research: sources/llvm-project/lldb/tools/debugserver/source/MacOSX/Genealogy.h

## Purpose
`Genealogy.h` declares the data model and SPI function pointers used to collect Darwin activity tracing information for debugged threads.

## Important APIs and Data Structures
- `Breadcrumb` records breadcrumb id, activity id, timestamp, and name.
- `Activity` records activity start, id, parent id, name, and reason.
- `Message` records timestamp, activity id, trace id, thread id, type, image-info index, and formatted message text.
- `ThreadActivity` groups one current activity with message and breadcrumb lists.
- `ProcessExecutableInfo` stores an image path and UUID.
- Public methods include `Clear`, `GetGenealogyInfoForThread`, `GetProcessExecutableInfosAtIndex`, and `AddProcessExecutableInfo`.
- Private members store dynamically resolved libtrace SPI pointers and caches.

## Control Flow
The header defines a lazy cache model: callers ask for a thread's genealogy info, and the implementation populates `m_thread_activities` as needed through `GetActivities`. Process executable information is accumulated separately and referenced from messages by one-based index.

## Dependencies
The header includes Mach task types, `<map>`, `<pthread.h>`, `<string>`, `<vector>`, `GenealogySPI.h`, and `MachThreadList.h`. It uses `nub_thread_t` without directly including `DNBDefs.h`, relying on included headers to provide it.

## Integration Points
The class is embedded in `MachProcess`, which supplies the process id, Mach task, and current `MachThreadList`. The stored process executable info can be queried later to resolve message image indices.

## Risks
- The class is not internally synchronized; it assumes serialized access from process-stop handling.
- Private SPI function pointer signatures must match the OS implementation exactly.
- `m_diagnosticd_call_timed_out` affects future per-thread queries until `Clear()` is called.
- `ProcessExecutableInfo::image_uuid` must be initialized before comparison/use.

## Test and Build Signals
Build coverage should verify availability of block function pointer syntax and SPI typedefs. Behavioral testing should use controlled or mocked SPI callbacks to validate thread activity assembly, timeout behavior, and executable-info index management.
