# Research: sources/llvm-project/lldb/source/DataFormatters/LanguageCategory.cpp

## Purpose

`LanguageCategory.cpp` wraps formatter data supplied by a language plugin. It manages a language's type category, hardcoded formatter finders, per-language formatter cache, and enabled/disabled state.

## Important APIs and Data Structures

- `LanguageCategory` stores `TypeCategoryImplSP`, hardcoded format/summary/synthetic finder lists, a `FormatCache`, and an enabled flag.
- The constructor queries `Language::FindPlugin(lang_type)` for category and hardcoded formatter callbacks, then enables the category.
- `Get<T>()` looks up plugin-provided category formatters with cache support.
- `GetHardcoded<T>()` runs hardcoded callback lists until one returns a formatter.
- `GetHardcodedFinder<T>()` is specialized for format, summary, and synthetic pointer types.

## Control Flow

On construction, absence of a language plugin leaves category and callback lists empty but still marks the wrapper enabled. `Get()` exits early without a category or when disabled, checks the per-language cache by type key, asks the category to resolve against the match vector, and caches cacheable results. `GetHardcoded()` exits when disabled, then iterates the relevant callback list using the value object, dynamic-value policy, and `FormatManager`.

Enable/disable forwards to the underlying category when present and updates the wrapper flag. `GetFormatCache()` exposes the cache so `FormatManager::Changed()` can clear it.

## Dependencies

The implementation depends on `Language`, `FormatManager`, `FormatClasses`, `TypeCategory`, `TypeFormat`, `TypeSummary`, `TypeSynthetic`, `FormatCache`, `ValueObject`, and LLDB formatter shared-pointer types.

## Integration Points

`FormatManager` creates and queries `LanguageCategory` objects during formatter lookup. Language plugins provide the formatter category and hardcoded callbacks consumed here. Category enablement is exposed through `DataVisualization::Categories::Enable/Disable(language)`.

## Risks

Language categories cache negative and positive results, so cache clearing on formatter changes is required. A missing plugin yields an enabled wrapper with no category, which is harmless but can hide configuration issues. Hardcoded finder order is significant and the first non-null result wins. Category lookup uses the value object's runtime language, which may differ from the wrapper language candidate.

## Test/Build Signals

Build signals include language plugin and formatter code compiling. Runtime signals include language-specific formatter lookup, language category enable/disable, hardcoded formatter fallback, cache hits and invalidation, and behavior when no plugin exists for a language type.
