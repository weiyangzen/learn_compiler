# Research: sources/llvm-project/clang-tools-extra/clang-doc/support/Utils.cpp

## Purpose
Implements path append helpers and default asset/template registration for clang-doc HTML and mustache Markdown output modes.

## Important APIs/Data Structures
Functions are `appendPathNative`, `appendPathPosix`, `getHtmlFiles`, and `getMdFiles`. They update `ClangDocContext` fields `UserStylesheets`, `JsScripts`, and `MustacheTemplates`.

## Control Flow
Path helpers normalize the base and append a child path. `getHtmlFiles` asserts the asset directory exists, inserts default CSS/JS if user assets are absent, builds paths for HTML mustache templates, and stores them in `CDCtx.MustacheTemplates`. `getMdFiles` performs similar registration for Markdown mustache templates under `assets/md`.

## Dependencies
Depends on `Utils.h`, LLVM `SmallString`, `StringRef`, filesystem/path APIs, and `Representation.h` through `ClangDocContext`.

## Integration Points
`ClangDocMain.cpp` calls these helpers after locating the installed share directory. HTML/MD mustache generators use the populated context to load templates and resources.

## Risks
Assertions reject missing asset directories only in assertion-enabled builds; release builds may continue with invalid template paths. Defaults are only inserted when the user-provided CSS/JS vectors are empty, so partial overrides can suppress built-in assets. Template names are string keys shared with generators.

## Test/Build Signals
Tests should verify default CSS/JS insertion, template key population, path style behavior, and user override behavior. Build requires support library and representation context visibility.
