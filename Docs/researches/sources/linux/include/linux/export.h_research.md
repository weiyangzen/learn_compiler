# Research: sources/linux/include/linux/export.h

## Purpose
Defines public `EXPORT_SYMBOL*` macros that mark kernel symbols available to modules with optional GPL license and namespace metadata.

## Important APIs/Data Structures
Macros include `EXPORT_SYMBOL()`, `EXPORT_SYMBOL_GPL()`, `EXPORT_SYMBOL_NS()`, `EXPORT_SYMBOL_NS_GPL()`, `EXPORT_SYMBOL_FOR_MODULES()`, `_EXPORT_SYMBOL()`, and internal `__EXPORT_SYMBOL()`. Assembly helpers emit `.export_symbol` records containing license string, namespace string, and symbol reference.

## Control Flow
At build time, macro expansion makes exported symbols addressable and emits assembler metadata. Modes vary for disabled exports, genksyms, assembly, normal C, and `CONFIG_GENDWARFKSYMS`.

## Dependencies
Includes compiler, linkage, and stringify headers. Behavior depends on `CONFIG_64BIT`, `__DISABLE_EXPORTS`, `__GENKSYMS__`, `__ASSEMBLY__`, `CONFIG_GENDWARFKSYMS`, and `DEFAULT_SYMBOL_NAMESPACE`.

## Integration Points
Used by core kernel and drivers to expose APIs to loadable modules. Integrates with modpost, genksyms/gendwarfksyms, module namespace enforcement, and module license checks.

## Risks
Export metadata is build-system-sensitive. LLVM assembler quirks shape string emission. Incorrect namespace/license choice changes module access policy. Disabled export mode is needed for reused code such as EFI stub/decompressor.

## Test/Build Signals
Signals include module builds, modpost export warnings, GPL-only symbol checks, namespace import checks, genksyms/gendwarfksyms builds, and assembly users.
