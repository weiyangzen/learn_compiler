# Research: sources/llvm-project/lldb/source/Plugins/Process/scripted/ScriptedProcess.cpp

## Purpose
Implements the scripted process plugin. It validates script-language support, constructs the script-side process object, and translates LLDB process operations into calls on `ScriptedProcessInterface`.

## Important APIs and Data Structures
Key functions are `CreateInstance`, `Initialize`, `Terminate`, the constructor, `DoLaunch`, `DoAttach`, `DoResume`, memory read/write, breakpoint enablement, memory-region enumeration, `DoUpdateThreadList`, `GetLoadedDynamicLibrariesInfos`, `GetMetadata`, `UpdateQueueListIfNeeded`, and `GetImplementation`. It uses `StructuredData` dictionaries and arrays for thread, image, and metadata exchange.

## Control Flow
Creation checks the target and supported script language, builds `ScriptedMetadata` from launch info, creates an interpreter-specific interface, and calls `CreatePluginObject`. Launch and attach call the script object, then update private state and PID. Thread updates fetch a dictionary, sort numeric string keys, create `ScriptedThread` objects, validate register contexts, and add them to the new thread list. Loaded-image refresh converts script dictionaries into `ModuleSpec`s, creates or finds modules, applies load addresses and optional slide, and notifies the target.

## Dependencies
Depends on `Debugger`, `PluginManager`, command option headers, `ScriptInterpreter`, `MemoryRegionInfo`, `Queue`, `RegisterContext`, `LLDBLog`, `ScriptedMetadata`, `ObjectFilePlaceholder`, and many `Target` facilities. It uses LLVM string conversion, arrays, and error helpers.

## Integration Points
Integrates the process plugin manager with script interpreter interfaces, target module lists, breakpoint sites, queue lists, thread lists, and placeholder object files for missing images. It is the C++ bridge between `Process` virtual methods and Python scripted process methods.

## Risks
Risks include trusting script dictionaries with weak schema validation, sorting thread keys lexicographically unless converted, possible bad address arithmetic in memory-region iteration, partial memory copies, unsupported hardware breakpoints, and placeholder modules that may mask missing object files. State transitions are synthetic and may not mirror native process behavior.

## Test/Build Signals
Build signals are plugin registration and successful linking against process, interpreter, and object-file placeholder components. Tests should drive script implementations through launch/attach, empty and malformed thread dictionaries, invalid register info, memory failures, breakpoint creation, loaded image dictionaries with path/uuid/slide, and queue metadata.
