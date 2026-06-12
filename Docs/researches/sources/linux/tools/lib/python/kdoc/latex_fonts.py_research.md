# Research: sources/linux/tools/lib/python/kdoc/latex_fonts.py

## Purpose
Detects problematic variable-format Noto CJK fonts that can break XeTeX/xeCJK PDF documentation builds, and returns an actionable diagnostic message.

## Important APIs/Data Structures
`LatexFontChecker` carries a modified environment with `XDG_CONFIG_HOME` pointing at a denylist config directory. `description()` returns the module help text. `get_noto_cjk_vf_fonts()` returns sorted variable Noto CJK font paths. `check()` returns `None` when no issue is found or a formatted warning block when variable fonts are visible.

## Control Flow
Initialization compiles a CJK font-family regex and derives the denylist directory from argument or `FONTS_CONF_DENY_VF`. `get_noto_cjk_vf_fonts()` runs `fc-list : file family variable`, filters `variable=True`, extracts matching font files, and sorts them. `check()` formats the result and references the helper script path.

## Dependencies
Uses `os`, `re`, `subprocess`, `textwrap`, `sys`, `fc-list`, and fontconfig/XeTeX environment behavior.

## Integration Points
Invoked from documentation build error handling for `make pdfdocs`, especially translation PDFs using CJK fonts.

## Risks
Hard exits on `fc-list` failure. Detection depends on current fontconfig output format and Noto family names. The denylist location changes process environment only for the subprocess, so callers must separately apply it to actual PDF builds.

## Test/Build Signals
Mock `subprocess.run()` for present/absent variable fonts, command failure, and denylist environment. Build signal is a clear diagnostic only when variable Noto CJK fonts are visible.
