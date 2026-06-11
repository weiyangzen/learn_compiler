# Research: sources/libabigail/tests/test-read-write.cc

Source group: `group-004748-cd8f370e961b`
Grouped report: `Docs/researches/groups/group-004748-cd8f370e961b_research.md`

## `sources/libabigail/tests/test-read-write.cc`
- Purpose: ABI XML round-trip/regression harness driven by `abilint`.
- Important symbols/config: `InOutSpec` maps input XML, optional suppression spec, reference output, and generated output. `test_task::perform()` resolves paths, validates existence with `check_file`, guesses input type with `guess_file_type`, optionally adds `--suppr` to `tools/abilint`, writes output, then diffs against the reference file.
- Dependencies/integration/risks/study notes: it validates the XML reader/writer path indirectly through `abilint`. Some locals (`environment_sptr env`, `translation_unit_sptr tu`, `corpus_sptr corpus`) are unused in the visible body, suggesting harness evolution. On failure, `main()` may rerun the stored diff command to dump context, so failure output is intentionally noisy but developer-friendly.
