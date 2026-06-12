# Research: sources/linux/tools/sound/dapm-graph

## Purpose

`dapm-graph` converts ALSA SoC DAPM debugfs state into a Graphviz graph. It can read a local sound card, copy state from a remote target over SSH/SCP, or process a previously captured local tree.

## Important APIs/Data Structures

Style variables define Graphviz attributes for powered components and widgets. `grab_remote_files()` copies debugfs DAPM files into a tarball because direct recursive copy would lose debugfs file contents. `process_dapm_widget()` parses widget state, type, and input routes. `process_dapm_component()` emits component subgraphs and widget nodes. `process_dapm_tree()` builds the overall dot graph. `main()` parses `-c`, `-r`, `-d`, `-o`, `-D`, and `-h`.

## Control Flow

The script validates one input mode, creates a temporary directory, optionally collects remote files, then walks the DAPM tree. Root widgets are processed as `ROOT`; component directories become Graphviz clusters. Widget files contribute styled nodes and input edges. The generated dot file is copied to the requested dot path, and non-dot output extensions trigger `dot -T<fmt>` rendering.

## Dependencies

It depends on POSIX shell utilities, debugfs layout under `/sys/kernel/debug/asoc`, `ssh`, `scp`, `find`, `tar`, `awk`, `sed`, `grep`, and optionally Graphviz `dot` for rendered images. Remote mode requires compatible shell utilities on the target.

## Integration Points

The tool integrates with kernel ASoC DAPM debugfs files and graph visualization workflows. It is useful for audio driver developers inspecting power-state routing after boot or after audio use cases.

## Risks

Parsing is tied to current debugfs text formats, including `in` route line quoting and `bias_level` contents. Widget and component names are inserted into dot labels with limited escaping. Remote collection runs shell commands on the target and assumes paths/names are safe. If output lacks an extension, the tool errors.

## Test/Build Signals

There is no compile step. Success is a generated `.dot` file and, for rendered formats, an output image. Failures are explicit validation errors, missing debugfs/card paths, SSH/SCP errors, or missing `dot`.
