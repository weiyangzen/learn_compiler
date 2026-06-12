# Research: sources/linux/tools/lib/python/kdoc/enrich_formatter.py

## Purpose

`enrich_formatter.py` defines an argparse formatter that preserves description line breaks and enriches help output, especially positional arguments and ReST-style inline literals.

## Important APIs and Data Structures

The main class is `EnrichFormatter(argparse.HelpFormatter)`. Important methods are `__init__()`, `enrich_text()`, `_fill_text()`, `_format_usage()`, and `_format_action_invocation()`. The `_tty` flag records whether stdout is a terminal.

## Control Flow

Construction records terminal status. `enrich_text()` converts ``text`` markup to ANSI bold only for TTY output. `_fill_text()` preserves original line breaks while adding indentation. `_format_usage()` rebuilds the usage line, uppercasing argument destinations and bolding positional arguments through markup enrichment. `_format_action_invocation()` applies the same positional formatting to action descriptions.

## Dependencies

The module depends on `argparse`, `re`, and `sys`.

## Integration Points

This formatter can be supplied to command-line tools in the KDoc suite so help text remains readable while preserving ReST-oriented documentation snippets.

## Risks

Only ``text`` markup is transformed, and only on TTY output. Usage rendering is custom and may not match every argparse edge case, especially complex option groups or unusual nargs formatting.

## Test and Build Signals

Signals include line-preserving descriptions, bold terminal rendering for inline literals and positional arguments, plain output when stdout is not a TTY, and option invocations remaining comma-separated without accidental positional formatting.
