# Research: sources/linux/scripts/kconfig/streamline_config.pl

## Purpose
`streamline_config.pl` generates a reduced kernel configuration by keeping modules currently loaded on the system and disabling unused modular options. It backs `localmodconfig` and `localyesconfig` workflows.

## Important APIs/Data Structures
The script tracks `%depends`, `%selects`, `%prompts`, `%objects`, `%config2kfile`, `%defaults`, `%modules`, `%configs`, `%orig_configs`, and `%setconfigs`. Key routines include `read_config()`, `read_kconfig()`, `convert_vars()`, `parse_config_depends()`, `parse_config_selects()`, `loop_depend()`, `loop_select()`, and `in_preserved_kconfigs()`.

## Control Flow
It finds an input config, parses options, scans Kconfig files for dependency/select/default/prompt metadata, scans Makefiles/Kbuild files for `obj-$(CONFIG_*)` mappings, reads loaded modules from `LSMOD` or `lsmod`, maps modules to configs, expands required dependencies/selects until stable, then rewrites the config stream with unused module entries disabled or promoted to `y` for localyesconfig.

## Dependencies
It depends on Perl, `Getopt::Long`, `find`, optional `scripts/extract-ikconfig`, current kernel module state, Kconfig source paths, and Makefile object naming conventions.

## Integration Points
Kbuild invokes it for local configuration targets. It consumes Kconfig syntax and kbuild object assignments but does not use the C Kconfig parser.

## Risks
The parser is regex-based and intentionally approximate, so unusual Kconfig or Makefile constructs can be missed. It runs host commands and reads host module state, making output environment-sensitive. Missing module-to-config mappings are reported but may require manual follow-up.

## Test/Build Signals
Useful signals are successful `make localmodconfig` or `make localyesconfig`, debug output via `LOCALMODCONFIG_DEBUG`, and final integrity warnings about modules that lacked enabled configs.
