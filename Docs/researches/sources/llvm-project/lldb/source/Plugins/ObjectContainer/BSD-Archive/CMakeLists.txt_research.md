# Research: sources/llvm-project/lldb/source/Plugins/ObjectContainer/BSD-Archive/CMakeLists.txt

## Purpose
This CMake file builds LLDB's BSD archive object-container plugin.

## Important APIs/data structures
It defines `lldbPluginObjectContainerBSDArchive` as a plugin library with `ObjectContainerBSDArchive.cpp`.

## Control flow
CMake compiles the implementation and links it into LLDB's plugin set. The parent `ObjectContainer` CMake file supplies plugin-kind categorization.

## Dependencies
The target links LLVM `Support` and LLDB `Core`, `Host`, and `Symbol`, reflecting use of plugin registration, filesystem mapping, module specs, and object-file discovery.

## Integration points
This build target makes the `bsd-archive` plugin available for LLDB's `ObjectContainer::FindPlugin` and module-spec enumeration paths.

## Risks
The implementation depends on LLVM archive parsing and LLDB filesystem APIs; missing `lldbHost` or `Support` would cause link failures. New archive behavior requiring target/process APIs would need link-list updates.

## Test/build signals
Successful builds produce the BSD archive plugin. Tests should open static `.a` files, thin archives, and archives nested in other containers.
