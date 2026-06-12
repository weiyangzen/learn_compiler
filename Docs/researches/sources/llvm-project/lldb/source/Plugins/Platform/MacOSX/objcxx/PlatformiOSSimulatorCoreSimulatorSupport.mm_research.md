# Research: sources/llvm-project/lldb/source/Plugins/Platform/MacOSX/objcxx/PlatformiOSSimulatorCoreSimulatorSupport.mm

## Purpose
Implements the CoreSimulator C++ wrapper layer using Objective-C runtime calls into Xcode's CoreSimulator framework.

## Important APIs/data structures
Implements wrapper constructors/accessors, `ModelIdentifier` and `OSVersion` parsers, comparison operators, `Device::Boot`, `Device::Shutdown`, `Device::Spawn`, `HandleFileAction`, and `DeviceSet` discovery/filtering. It declares a fake `LLDBCoreSimulatorSupport` protocol to silence selector warnings.

## Control flow
Device and runtime accessors lazily query Objective-C objects. Boot and shutdown call CoreSimulator APIs and translate `NSError` into `Status`. Spawn builds an options dictionary containing standalone/debug flags, arguments, environment, and stdio file descriptors, handles PTY/open file actions, then calls `spawnWithPath`. Device-set discovery gets a `SimServiceContext` for the Xcode developer directory, queries the default device set, filters available devices, and selects the highest model/runtime device for a product family.

## Dependencies
Depends on Foundation, CoreFoundation, Objective-C selectors, LLDB `ProcessLaunchInfo`, `PseudoTerminal`, `FileAction`, `NativeFile`, `Status`, and LLVM string utilities.

## Integration points
Provides simulator device enumeration and launch functionality to MacOSX simulator platform code. It bridges LLDB launch metadata into CoreSimulator spawn options.

## Risks
CoreSimulator is accessed dynamically through selectors rather than linked typed APIs, so selector drift can fail at runtime. File-action support rejects close/dup actions and only handles opens. Version/model comparisons may access missing components if versions have different lengths.

## Test/build signals
Build requires Objective-C++ and Apple frameworks. Runtime tests should cover unavailable CoreSimulator, device enumeration, boot/shutdown error translation, PTY stdio handling, environment propagation, and spawn failure reporting.
