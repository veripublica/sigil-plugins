# Changelog — epubsana for Sigil

This plugin is versioned independently of epubsana and of the other plugins
in this repository. The version Sigil shows comes from `plugin.xml`.

## [0.2.1] — 2026-12-28

- **A chapter missing from the manifest can be put back inside Sigil.** When
  the spine lists a chapter whose file is in the book but not in the manifest,
  epubsana offers to restore its manifest item. Until now, choosing that fix
  made the plugin refuse the whole repair, with the other fixes you had
  ticked. Thanks to BeckyEbook and KevinH.
- **The result tells you when a repair uncovered more.** A fatal error, such as
  an undeclared `&nbsp;`, hides other defects from epubsana until it is
  repaired. The result window now says how many more fixes came up, and to run
  the plugin again to see them. Fixes you left unticked are not counted. This
  is rare in Sigil, which by default mends such files when it opens a book.

## [0.2.0] — 2026-12-24

- **When the plugin updates epubsana, it links to what changed.** The window
  says "updated epubsana A to B — what's new", and the link opens epubsana's
  release notes.

## [0.1.0] — 2026-11-19

- First release. An edit plugin: epubsana repairs the book open in Sigil, with
  the fixes you choose. Safe fixes are ticked; fixes that make a visible
  change are not.
- The repair is carried into Sigil whole or not at all. The book is read back
  out of Sigil and compared with epubsana's output before Sigil takes any
  change. The book is not saved for you.
- Fixes Sigil cannot take, or makes itself (the EPUB version, media-types, the
  container), are listed but not offered.
- In an Automate list, only the safe fixes are applied, with the same checks.
- Downloads and verifies epubsana 0.42.0 or newer on first use, keeps it
  current, and tells you when a newer version of the plugin is out.
