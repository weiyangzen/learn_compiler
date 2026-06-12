# Research: sources/llvm-project/lldb/source/Plugins/Highlighter/Default/DefaultHighlighter.h

## Purpose
This header declares LLDB's fallback highlighter class.

## Important APIs/data structures
`DefaultHighlighter` derives from `Highlighter`, returns the name `"none"`, overrides `Highlight`, and declares plugin lifecycle methods `CreateInstance`, `Initialize`, `Terminate`, `GetPluginNameStatic`, and `GetPluginName`.

## Control flow
Only inline name/plugin-name accessors execute in the header. Cursor highlighting and plugin manager interaction are implemented in the `.cpp`.

## Dependencies
The header includes `lldb/Core/Highlighter.h`, which supplies the base interface and highlight style types.

## Integration points
This class is used wherever LLDB needs a highlighter object but no syntax-aware language plugin applies. Its `CreateInstance` hook allows plugin-manager construction.

## Risks
The public name `"none"` communicates no syntax highlighting, while plugin name is `"Default Highlighter"`; callers must not confuse display name with plugin identifier. The class relies on base-class virtual destruction.

## Test/build signals
Build validation is inclusion by `DefaultHighlighter.cpp`. Runtime tests should instantiate through the plugin factory and call `Highlight` through the base class.
