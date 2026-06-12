# Research: sources/llvm-project/lldb/tools/debugserver/source/MacOSX/Genealogy.cpp

## Purpose
`Genealogy.cpp` implements collection of Darwin os_activity and os_trace diagnostic information for a debugged process. It dynamically resolves private libtrace SPI, queries diagnosticd for activity data, and maps current activities, breadcrumbs, and messages back to Mach thread IDs.

## Important APIs and Data Structures
- The constructor resolves SPI functions with `dlsym(RTLD_DEFAULT, ...)`.
- `GetGenealogyInfoForThread(pid, tid, thread_list, task, timed_out)` lazily populates activity data and returns a `ThreadActivitySP`.
- `Clear()` drops cached thread activities and resets the timeout flag.
- `GetActivities(pid, thread_list, task)` performs the diagnostic query and builds per-thread results.
- `AddProcessExecutableInfo()` deduplicates image UUID/path entries and returns one-based indices.
- `GetProcessExecutableInfosAtIndex()` retrieves a stored executable-info entry by one-based index.

## Control Flow
The first lookup after a clear calls `GetActivities` unless a diagnosticd timeout has already occurred. `GetActivities` first verifies all required SPI pointers. It then starts an asynchronous `os_activity_diagnostic_for_pid` request, iterates the returned process list, collects breadcrumbs, activities, process-wide messages, current thread-to-activity mappings, and thread-specific messages. It waits up to half a second on a dispatch semaphore; a timeout suppresses additional attempts until `Clear()`. After collection, it joins mappings, activities, breadcrumbs, and messages into `m_thread_activities`.

## Dependencies
The file includes `<Availability.h>`, `<dlfcn.h>`, `<string>`, `<uuid/uuid.h>`, `DNBDefs.h`, `Genealogy.h`, `GenealogySPI.h`, and `MachThreadList.h`. It depends on blocks, Grand Central Dispatch, Mach task/thread identifiers, libtrace SPI symbols, and UUID helpers.

## Integration Points
`MachProcess` owns a `Genealogy m_activities` member and exposes `GetGenealogyInfoForThread` and `GetGenealogyImageInfo`. This lets thread-stop reporting surface activity names, breadcrumbs, trace messages, and image information.

## Risks
- The SPI is private and resolved dynamically; missing or changed symbols disable genealogy collection.
- The diagnostic callback fills block-captured containers; correctness depends on the semaphore wait and callback completion timing.
- `m_os_activity_messages_for_thread` is used without being included in the initial all-required-symbol check, even though it is called later when activities exist.
- `GetProcessExecutableInfosAtIndex()` uses `idx <= m_process_executable_infos.size()` after decrement; when `idx == size`, it can index one past the vector end.
- Messages returned by `m_os_trace_copy_formatted_message` appear to be copied into `std::string`, but the original allocation ownership is not handled in this file.

## Test and Build Signals
Build signals require Darwin blocks, dispatch, Mach, and UUID support. Tests or diagnostics should cover missing SPI symbols, diagnostic timeout, processes with no activities, thread-specific messages, executable info deduplication by UUID, and one-based image index lookups.
