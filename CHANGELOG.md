# Changelog

## [1.4.1] - 2026-12-09

### Changed
- Picks up game-common 1.26.0: countdowns and timers measure fractions of a
  second (a round ends on time), and in the board zoom several short drags
  add up.

## [1.4.0] - 2026-12-09

### Added
- More than twice as many English words, hand-written: Classic 1,253 (was
  500), History 691 (264), Geography 757 (264), Pop culture 580 (240),
  Science 593 (240), Food 588 (232), Kids 583 (240); 5,045 in all (was
  1,980), about 4,350 distinct across packs. The no-repeat history (5,000
  words) still covers them all.
- English grids are dealt from the bigger lists, so a two-reader game in
  English deals other grids than before: both readers need this version.

### Removed
- Owner's content rule (2026-12-09): no character, film, series or product
  still under copyright or trademark, in both languages (superheroes, Disney
  and Pixar, Star Wars, Harry Potter, Tolkien, Tintin, Asterix, Smurfs,
  video games, brand toys, copyrighted films and TV shows...), and Guy Fawkes.
  The Pop culture packs are refilled with public-domain tales, myths,
  classics, stage, circus and music words: English 741 words, French 493
  (was 512). Grids dealt from the same seed, the Daily Challenge and
  two-reader codes differ from before: both readers need this version.

### Changed
- Picks up game-common 1.25.0: board zoom with clue bands on every side,
  board refreshes through the screen.


## [1.3.8] - 2026-12-09

### Changed
- Picks up game-common 1.24.0: a shared Display setting in the menu (larger
  text, thicker grid lines, landscape controls on the left; one choice for
  every game), and the Records screen and Daily Challenge solves where the
  game reports them.

## [1.3.7] - 2026-12-09

### Changed
- Picks up game-common 1.23.0: timers and play time stop while the reader
  sleeps, and a saved game that can no longer be read offers to start a new
  one instead of keeping the game from opening.

## [1.3.6] - 2026-12-09

### Changed
- Picks up game-common 1.22.1: the category table knows the games released
  on 2026-11-30. No change to this game.

## [1.3.5] - 2026-11-30

### Changed
- Picks up game-common 1.22.0: grid topology and hexagon drawing for the new
  board variants, and the Daily Challenge's board of the day. No change to
  this game.

## [1.3.4] - 2026-11-24

### Changed
- Picks up game-common 1.20.0: a deferred action no longer runs once the
  game is closed or a new game has started, and the game is saved a few
  seconds after a move instead of after every one, and at once on close,
  suspend or power-off.

## [1.3.3] - 2026-11-24

### Changed
- Picks up game-common 1.19.0: with the Dashboard installed, the title bar's
  close icon becomes a house that goes back to it.

## [1.3.2] - 2026-11-24

### Changed
- Picks up game-common 1.18.0: a status line cut off with "…" opens in full
  when tapped, so a long hint can be read.

## [1.3.1] - 2026-11-18

### Changed
- Picks up game-common 1.17.0 (a board redraw fix used by chess, binairo and
  tatami; no change in this game).

## [1.3.0] - 2026-11-10

### Added
- Double Agents (FR Agents doubles), a mode for two players with a reader
  each, listed under Tools → Games → Two readers. Both readers deal the
  same 25 words from a five-digit game code; each shows only its own
  player's key (9 agents, 3 assassins; 15 agents in all, the keys overlap).
  Give clues in turn, guess on both readers, and find every agent within 11
  or 9 turns. Needs game-common 1.16.0.

## [1.2.0] - 2026-11-10

### Added
- Twice as many French words in every pack: Classic 881 (was 440), Food
  501 (240), Geography 554 (272), History 527 (263), Kids 481 (240), Pop
  culture 512 (240), Science 499 (240). The game remembers the last 5,000
  words it dealt (was 3,000), so they all come up before any repeats.

## [1.1.3] - 2026-11-09

### Fixed
- A language tried once in the game no longer sticks for good: the game
  now starts in KOReader's language (French when KOReader is in French),
  and a language picked in the game holds until KOReader's language changes.

## [1.1.2] - 2026-11-04

### Fixed
- A game no longer crashes when an outdated plugin is installed alongside:
  shared modules left behind by an older plugin are replaced by this
  plugin's own copy instead of being used as they are.

## [1.1.1] - 2026-11-04

### Changed
- Uses less memory: the game loads when you open it, not when KOReader
  starts, so it no longer takes memory or startup time while unplayed.

## [1.1.0] - 2026-11-03

### Changed
- Fresh words on every grid: the game remembers the words already dealt, per
  language, and a new grid takes words not seen yet; a word only comes back
  once every word of the selected packs has been on a grid (about 70 grids
  with all packs).
- French "History & people" pack: Coco Chanel and Dior, better known as
  fashion brands, replaced by Champollion and Vauban.

## [1.0.2] - 2026-11-02

### Changed
- Picks up game-common 1.10.0: the shared Tools → Games menu also lists
  the games' new "· multiplayer" entries under Party & quiz.

## [1.0.1] - 2026-11-02

### Changed
- Listed under **Tools → Games**, grouped by category, instead of its own
  entry in the Tools menu (game-common 1.9.1).

## [1.0.0] - 2026-10-30

### Added
- First release: two teams, a 5×5 grid of words, a hidden 9/8/7/1 key.
- Spymaster key view behind a hand-over screen; any tap hides it again.
- Clue entry (word + number) shown in the status line; the turn ends on a
  bystander, an enemy agent, or after number + 1 guesses; End turn button.
- E-ink patterns for the revealed cards (black, striped, grey, crossed).
- Wins counted across games; game saved and restored.
- Seven word packs selectable in the menu (Classic, History & famous people,
  Geography & monuments, Pop culture, Science & nature, Food, Kids): 1873
  distinct English and 1785 distinct French words, common nouns and famous names.
