# Research: sources/linux/tools/net/sunrpc/xdrgen/xdrgen

## Purpose
`xdrgen` is the command-line entry point for converting XDR specifications into Linux-kernel C declarations, definitions, source encoders/decoders, or syntax validation.

## Important APIs/Data Structures
The script defines metadata (`__version__`, author, license), adjusts `sys.path` to include its directory and an install-time `@pythondir@`, imports four subcommand modules, and builds an `argparse` parser with `definitions`, `declarations`, `lint`, and `source` subcommands.

## Control Flow
`main()` builds the top-level parser, registers shared options such as `--annotate`, `--language`, `--peer`, and source-specific `--no-enum-validation`, attaches each subparser to a `subcmd()` function, parses argv, and calls `args.func(args)`. The module exits with status 1 on keyboard interrupt or broken pipe.

## Dependencies
It depends on Python 3, `argparse`, `pathlib`, and local modules under `subcmds`. Downstream subcommands depend on Lark and Jinja2.

## Integration Points
This is the public CLI over the parser, AST transformer, and generators. Build or install systems can invoke it to generate headers/source from `.x` protocol files.

## Risks
The `--language` options use `action="store_true"` with default `"C"`, so specifying the option directly would set a boolean rather than a language string. The install placeholder `@pythondir@` must be substituted or harmless in the runtime environment.

## Test/Build Signals
`xdrgen --version` should print `0.2`. `xdrgen lint file.x`, `xdrgen definitions file.x`, `xdrgen declarations file.x`, and `xdrgen source --peer server file.x` are the main end-to-end checks.
