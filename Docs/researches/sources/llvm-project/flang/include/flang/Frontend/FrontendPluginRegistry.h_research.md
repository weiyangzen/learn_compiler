# Research: sources/llvm-project/flang/include/flang/Frontend/FrontendPluginRegistry.h

## Purpose
This header declares the registry used to discover and instantiate Flang frontend plugins. Plugins are implemented as `PluginParseTreeAction` subclasses.

## Important APIs/Data Structures
`FrontendPluginRegistry` is an alias for `llvm::Registry<PluginParseTreeAction>`. The header also declares an extern template instantiation for LLVM's registry over Flang plugin actions.

## Control Flow
Plugins register themselves with LLVM's registry mechanism. When the frontend is asked to run a plugin action, tooling can search the registry for the requested action name and execute the associated `PluginParseTreeAction`.

## Dependencies
The file depends on `FrontendActions.h` for `PluginParseTreeAction` and LLVM `Registry`. It does not define plugin loading itself.

## Integration Points
`FrontendOptions` stores plugin paths and action names. `CompilerInvocation`/frontend tooling parse those options, load plugins, and use this registry to find actions.

## Risks
Registry visibility and extern template linkage must align with plugin/shared-library builds. Plugin actions inherit prescan/parse/sema behavior, so registry users must choose the correct plugin lifecycle and diagnostic handling.

## Test/Build Signals
Builds should verify the extern template links correctly. Plugin tests should load a sample plugin, locate it in `FrontendPluginRegistry`, and confirm `PluginParseTreeAction::createOutputFile()` honors frontend output options.
